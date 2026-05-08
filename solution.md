# WorkLog Settlement System — Solution

## Q1: Design Choices — The Settlement Contract

### 1) When do review numbers and executed settlement numbers diverge?

They diverge whenever data changes in the time gap between:
- `fetchWorklogs(userId, "OPEN")` in `use-settlement.ts` (initial load/poll), and
- `POST /api/settlements/run/:userId` in `api.ts` (execution).

Concrete scenarios:
- A new `adjustment` is added/edited/deleted on an open worklog after page load.
- A new `time_segment` is inserted on an open worklog after page load.
- A worklog status changes (reopened/settled) between preview and confirm.
- Another admin/process settles some of the same worklogs before this admin clicks confirm.
- Polling has not fired yet, so frontend state is stale while backend reads fresh DB state.

### 2) UX consequence when they diverge

`SettlementReview.tsx` renders the success view from `settlementResult.totalAmount`, which comes from backend response in `use-settlement.ts` (`result.remittance.totalAmount`), not from `previewTotal`.

Consequence: the admin can approve one amount and then see a different executed amount, but there is no explicit mismatch warning, diff explanation, or re-approval gate. The signal is weak and easy to miss.

### 3) Empty POST contract + retries

Because the POST sends only `userId` (no reviewed worklog IDs, no expected totals, no idempotency key), retries under unreliable networks can cause consistency problems:
- Duplicate/ambiguous execution attempts (at-least-once delivery semantics).
- Client cannot prove which exact dataset it approved.
- Server cannot safely dedupe by request identity.

`settledWorkLogIds` Set:
- **Helps a little** only within one process lifetime for duplicate IDs in memory.
- **Does not solve** cross-process, restart, or distributed retries.
- **Can hurt** because it is never cleared; reopened worklogs may be skipped forever in that process.

### 4) What robust settlement contract should be

- Frontend sends: reviewed `workLogIds`, expected per-worklog amounts, expected total, and `idempotencyKey` (or settlement draft token/version).
- Backend validates: requested IDs are still open, recomputed amounts match expectations (or returns conflict), and version has not changed.
- Backend executes in one DB transaction: create remittance, create line items, update statuses/marks atomically.
- Retries: keyed by idempotency key; repeat request returns the same prior result, not a new settlement.

---

## Q2: Trace the State

### 1) Local state before confirm (poll did not fire)

`SettlementReview` still holds stale worklogs loaded earlier:
- WL-003 amount = `-250.00`
- WL-004 amount = `300.00`
- `previewTotal = 50.00`

Button still shows: **`Confirm Settlement — $50.00`**.

### 2) Backend recalculation at execution time

After ADJ-004 (+300) is inserted, backend fetches fresh rows:
- WL-003 segments = `250`, adjustments = `-500 + 300 = -200`, so WL-003 amount = `50`.
- WL-004 amount remains `300`.

Remittance total = `50 + 300 = 350`.

### 3) What admin sees after success + where to prevent mismatch

Admin sees success amount: **`$350.00`** (from backend response), not `$50.00`.

Mismatch locations:
- Frontend: `confirmSettlement` posts without any reviewed snapshot/expected total.
- API client: `runSettlement(userId)` sends no body.
- Backend: `runSettlementForUser` recalculates independently but never validates against reviewed intent.

### 4) Can this cause financial harm?

Yes. Example: admin policy says settlements over `$100` need second approval. Admin reviewed `$50` and clicked confirm, but actual executed amount became `$350` due to late adjustment. Funds are disbursed without required approval path.

---

## Q3: Predict the Failure Mode

### 1) Database state after `createRemittance` throws

- WL-003 status: `SETTLED`
- WL-004 status: `SETTLED`
- Remittance record for Bob: **none** (insert failed)
- Bob paid: **$0** (no remittance to drive payout)

### 2) Frontend after first 500

`use-settlement.ts` catch sets:
- `error = "Settlement failed. Please try again."`
- `isSettling = false`
- worklogs are **not** cleared (still stale local rows)

Admin sees error banner plus same table and confirm button, so they likely retry.

### 3) Retry behavior

Second call to `runSettlementForUser("USR-002")`:
- `db.getOpenWorkLogsByUser` returns `[]` (both worklogs already SETTLED).
- Service returns `null`.
- API returns `200` with `{ message: "No open worklogs found for this user." }`.

### 4) UI after retry response shape mismatch

Frontend assumes `SettlementResponse` and accesses `result.remittance.id`.  
With `{ message: ... }`, `result.remittance` is `undefined`, causing runtime error (`Cannot read properties of undefined`), caught by `confirmSettlement` catch.

Admin again sees generic failure banner.

### 5) Compound state after retry

- **Database:** WL-003/004 are `SETTLED`; no remittance exists.
- **In-memory Set:** contains `WL-003`, `WL-004` (in that running process).
- **Frontend (same tab):** stale worklogs + repeated failure banner.
- **Fresh admin view:** "No open worklogs to settle."
- **Recoverability:** not recoverable via normal flow; requires manual intervention (e.g., DB repair: reopen/reconstruct remittance and line items) and potentially process restart/Set reset.

---

## Q4: What Happens With THIS Input?

### Step 1 — POST segment + reopen

`POST /api/worklogs/WL-002/segments` inserts new segment, then `db.reopenWorkLog("WL-002")` sets WL-002 status to `OPEN`.

### Step 2 — Which worklogs are returned for USR-001 OPEN?

`db.getOpenWorkLogsByUser("USR-001")` returns:
- WL-001 (already OPEN)
- WL-002 (reopened by step 1)

### Step 3 — GET handler amount calculations

- WL-001:
  - TS-001: `4 * 75 = 300`
  - TS-002: `3.5 * 75 = 262.5`
  - Adjustments: none
  - Total: `562.5`

- WL-002:
  - TS-003: `6 * 75 = 450`
  - TS-004: `2 * 75 = 150`
  - New segment: `1.5 * 75 = 112.5`
  - Segment subtotal: `712.5`
  - ADJ-001: `-150`
  - Total: `562.5`

### Step 4 — Review screen values

Table amounts shown:
- WL-001: `$562.50`
- WL-002: `$562.50`

`previewTotal = 1125.00`  
Button: **`Confirm Settlement — $1125.00`**

### Step 5 — Settlement execution values

`runSettlementForUser("USR-001")` uses same source tables and equivalent arithmetic, so it computes the same two worklog amounts:
- WL-001 = `562.5`
- WL-002 = `562.5`

Remittance total = `1125.00`.

### Step 6 — Ledger arithmetic

- REM-001 (Jan): `450.00`
- REM-002 (Feb): `1125.00`
- **Total paid:** `450 + 1125 = 1575`

Correct total owed across all Alice work done to date:
- WL-001 final: `562.5`
- WL-002 final (all segments minus adjustment): `712.5 - 150 = 562.5`
- **Correct cumulative owed:** `562.5 + 562.5 = 1125`

**Overpayment:** `1575 - 1125 = 450`

### Step 7 — Why matching preview and execution is worse here

This is a silent failure mode: preview and execution agree on the same wrong number, so the admin gets false confidence and loses the anomaly signal that something changed or was mis-modeled. A mismatch at least signals risk; silent agreement hides systemic double-counting.

---

## Q5: Fix Evaluation

### Fix A — Backend `filterNewSegments`

#### 1) Which segments are kept?

With `lastSettledAt = 2025-01-31T18:00:00Z`:
- TS-003 (Jan 12): discarded
- TS-004 (Jan 13): discarded
- New February segment: kept

#### 2) Arithmetic with unfiltered adjustments

`newSegments total = 112.5`  
`adjustments total = -150` (ADJ-001 still included)  
Result = `112.5 - 150 = -37.5`

That is incorrect; Alice should receive the incremental `+112.5` for the new segment, not `-37.5`.

#### 3) Strict `>` boundary exclusion risk

If a legitimate segment has `createdAt` exactly equal to `lastSettledAt` (same timestamp precision/rounding), it is excluded by strict `>`.  
Practical likelihood: low-to-moderate under concurrent writes and timestamp truncation/precision mismatch.  
Financial impact: underpayment by that segment amount until manually corrected (or permanently if unnoticed).

### Fix B — Frontend pre-flight validation

#### 4) Does it prevent Q2 stale-preview issue?

It mitigates that specific stale-read case: if totals changed before click, frontend detects mismatch and stops before settlement call.

#### 5) Can data still change after pre-flight?

Yes. Data can change between pre-flight read and settlement execution. This is a **TOCTOU** race (time-of-check vs time-of-use).  
In financial systems this window is not safe to ignore.

#### 6) Are GET and settlement guaranteed to stay consistent?

No strict guarantee. They currently use equivalent formulas, but logic is duplicated:
- `GET /api/worklogs` computes inline in `api.ts`.
- Settlement uses `calculateWorkLogAmount` in `settlement.ts`.

Duplicated logic can drift in future edits.

### 7) Fundamental design flaw + structural fix

Root flaw: system does not record settlement membership at component level (which specific segments/adjustments were already paid). It tracks only worklog status/time, so reopening can re-include previously paid components.

Required structural change:
- **Data model:** add durable linkage from each payable item to settlement execution (e.g., `time_segments.settled_remittance_line_item_id`, `adjustments.settled_remittance_line_item_id`, or a junction table recording item→remittance).
- **Backend:** settle only currently-unsettled items; in one transaction:
  - lock/select eligible items,
  - create remittance + line items,
  - mark those exact items as settled with remittance reference.
- **Frontend:** review should display the exact item set or item-derived totals from a server-generated settlement draft/token, then confirm that draft with idempotency key.

This guarantees each segment/adjustment is paid at most once, regardless of timing, retries, restarts, or polling staleness.
