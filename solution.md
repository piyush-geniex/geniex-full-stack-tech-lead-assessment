# Q1: Design Choices — The Settlement Contract

## 1) When do preview and settlement diverge?

They diverge whenever data changes between:
- the frontend fetch (`fetchWorklogs` in `use-settlement.ts`), and
- the backend execution (`runSettlementForUser` in `settlement.ts`).

Concrete scenarios:
1. A new adjustment is inserted after page load.
2. A new time segment is inserted after page load.
3. Another process settles/reopens worklogs in that window.
4. Polling (30s) has not refreshed yet, so UI is stale.

## 2) Does UI signal mismatch?

No explicit signal.  
`SettlementReview.tsx` success view renders `settlementResult.totalAmount`, which is set from backend response in `use-settlement.ts`, not from `previewTotal`. Admin may see a different final number, but no “approved vs executed” warning.

## 3) What breaks without IDs/amounts/idempotency key?

`POST /api/settlements/run/:userId` has only `userId`, so retries are ambiguous:
- duplicate request vs new request cannot be distinguished,
- partial-failure recovery is unsafe,
- exactly-once execution is not guaranteed.

`settledWorkLogIds` only helps in one process lifetime. It is not durable and does not protect restart/multi-instance cases.

## 4) What should robust contract be?

- **Frontend sends:** selected IDs (ideally segment/adjustment-level), expected total/version hash, idempotency key.
- **Backend validates:** same records are still eligible and match expected snapshot; otherwise reject with conflict.
- **Execution:** one DB transaction with locking + durable idempotency record.
- **Retry:** same idempotency key returns same result.

---

# Q2: Trace the State

## 1) What does UI still show before poll?

Since poll has not fired:
- WL-003 = `-250.00`
- WL-004 = `300.00`
- `previewTotal` = `50.00`
- button: `Confirm Settlement — $50.00`

## 2) What does backend compute after ADJ-004 (+300)?

For WL-003:  
`(2*50 + 3*50) + (-500 + 300) = 250 - 200 = 50`

For WL-004:  
`5*60 = 300`

Remittance total = `50 + 300 = 350`

## 3) What number admin sees after success?

Admin sees `$350.00` (server result), not `$50.00` (preview).  
This should be prevented via contract validation (expected snapshot/totals + backend conflict checks), not only UI.

## 4) UX issue only or financial harm?

Financial harm is possible. Example: admin approves based on visible `$50`, but actual execution is `$350`, violating approval threshold policy.

---

# Q3: Predict the Failure Mode

## 1) DB state after `createRemittance` throws

- WL-003: `SETTLED`
- WL-004: `SETTLED`
- No remittance record for Bob
- Bob effectively not paid (no remittance to settle against)

## 2) Frontend after 500

`use-settlement.ts` catch sets error and resets `isSettling`, but does not clear `worklogs` (clear happens only in `try`).  
Admin sees error banner + stale rows and retries.

## 3) What happens on retry?

`getOpenWorkLogsByUser("USR-002")` returns none (already `SETTLED`).  
`runSettlementForUser` returns `null`.  
API returns `{ message: "No open worklogs found for this user." }`.

## 4) What does frontend do with that response?

`use-settlement.ts` expects `result.remittance.id` and `result.remittance.totalAmount`.  
Response has no `remittance`, so runtime error occurs and catch shows generic failure again.

## 5) Compound state

- **DB:** worklogs settled, remittance missing.
- **In-memory Set:** contains WL-003/WL-004.
- **Current admin UI:** repeated failure + stale display.
- **Fresh admin session:** no open worklogs.
- **Recovery:** requires manual data repair/reconciliation; normal flow cannot fix this.

---

# Q4: What Happens With THIS Input?

## Step 1: POST segment

`POST /api/worklogs/WL-002/segments` inserts new segment and calls `reopenWorkLog("WL-002")`.  
WL-002 status becomes `OPEN`.

## Step 2: Open worklogs for USR-001

`getOpenWorkLogsByUser("USR-001")` returns:
- WL-001
- WL-002 (reopened)

## Step 3: GET amount calculation

- **WL-001:** `4*75 + 3.5*75 = 300 + 262.5 = 562.5`
- **WL-002:** `6*75 + 2*75 + 1.5*75 - 150 = 450 + 150 + 112.5 - 150 = 562.5`

## Step 4: Review screen

Table:
- WL-001: `$562.50`
- WL-002: `$562.50`

Preview/button:
- total: `$1125.00`
- button: `Confirm Settlement — $1125.00`

## Step 5: Settlement execution

Backend recomputes the same way for open worklogs.  
Remittance total = `$1125.00`.

## Step 6: Ledger arithmetic

- January REM-001: `$450.00`
- February REM-002: `$1125.00`
- **Total paid:** `$1575.00`

Correct cumulative payable (count each component once):
- WL-001: `$562.50`
- WL-002 (all components once): `$562.50`
- **Correct total:** `$1125.00`

**Overpayment:** `$1575.00 - $1125.00 = $450.00`

## Step 7: Why matching preview+execution is worse

Because both are wrong in the same way, there is no visible mismatch signal to alert the admin. The system can overpay silently.

---

# Q5: Fix Evaluation

## Fix A — `filterNewSegments`

### 1) Which segments are kept?

With `lastSettledAt = 2025-01-31T18:00:00Z`:
- TS-003, TS-004: excluded
- new February segment: included

### 2) Is result correct if adjustments are unfiltered?

No.  
`112.5 + (-150) = -37.5` for WL-002, which is incorrect underpayment.

### 3) Risk of strict `>` boundary

If segment `createdAt === lastSettledAt`, it is excluded.  
Likely in edge timestamp precision scenarios; impact is missed payable amount.

## Fix B — Frontend pre-flight re-fetch

### 4) Does it fix Q2 stale-read case?

It mitigates it by re-checking before submit.

### 5) Can data still change after pre-flight?

Yes. This is TOCTOU (time-of-check to time-of-use).  
Not safe enough for financial correctness guarantees.

### 6) Are GET and settlement guaranteed identical?

No hard guarantee. Logic is duplicated:
- inline arithmetic in `api.ts` GET,
- `calculateWorkLogAmount` in `settlement.ts`.
They can drift.

## 7) Root cause and structural fix

Root cause: the system does not persist component-level settlement consumption (which segments/adjustments were already paid).  
Worklog-level status/timestamp is too coarse.

Required structural fix:
1. Persist per-segment/per-adjustment settlement linkage.
2. Settle only unsettled components in one transaction.
3. Add durable idempotency key handling.
4. Frontend submits explicit settlement contract (IDs/version/idempotency key), not only `userId`.
