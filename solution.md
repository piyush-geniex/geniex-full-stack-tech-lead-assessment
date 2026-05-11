# Q1 Design choices settlement contract

### 1) when preview and actual settlement diverge

This can happen any time data changes between initial load and confirm click.  
Code part: `use-settlement.ts` loads with `fetchWorklogs()` in `useEffect`, and later `confirmSettlement()` calls `runSettlement(userId)`.

Simple example:
- 10:00 screen load: WL-003 is `-250`, WL-004 is `300`, preview total = `50`
- 10:05 another admin adds adjustment `+300` to WL-003
- 10:06 user clicks confirm without fresh poll

Now frontend still thinks `50`, backend can settle `350`.

Other example cases:
- segment added after load
- adjustment edited/deleted after load
- worklog reopened/closed by another tool
- poll interval (30s) didnt refresh yet

### 2) what user sees when diverge happens

Code parts:
- button label uses `previewTotal` in `SettlementReview.tsx`
- `previewTotal` comes from `use-settlement.ts`
- success screen shows `settlementResult.totalAmount` (backend value)

Example:
- button says: `Confirm Settlement — $50.00`
- after submit, success says: `$350.00`

UI gives no explicit warning that approved value changed before execute.

### 3) only userId in POST + retry problem

Code part: `api-client.ts` `runSettlement(userId)` sends only userId in URL.

Example:
- network timeout, browser retries POST
- first attempt and second attempt have same payload (`/run/USR-002`)
- backend cannot know if retry or fresh intent

No `idempotencyKey`, no approved IDs, no expected amount snapshot.
So retry can process different current DB state.

About `settledWorkLogIds` in `settlement.ts`:
- helps only in one process memory
- restart clears it
- multi-instance means each node has diff memory Set
- can block valid future settlement if stale IDs remain

### 4) better contract

Frontend should send:
- `userId`
- reviewed `worklogIds`
- expected amount per worklog (or signed snapshot)
- `idempotencyKey` per confirm action

Backend should check:
- all IDs still `OPEN` and belong to user
- recomputed amounts match expected amounts
- same idempotency key not already completed

Code-level expectation:
- add validation in `POST /api/settlements/run/:userId` handler (`api.ts`)
- execute settlement + status + line items in one DB transaction (`settlement.ts` + `db.ts`)

---

# Q2 Trace the state

### 1) local state before click

Code part: `use-settlement.ts` keeps `worklogs` in state until next poll/update.

Given your scenario (no poll fired):
- WL-003 = `-250`
- WL-004 = `300`
- preview = `50`
- button still shows `$50.00`

### 2) backend result after ADJ-004

Code part: `settlement.ts` calls `db.getTimeSegments`, `db.getAdjustments`, then `calculateWorkLogAmount`.

Example math:
- WL-003 segments: `2*50 + 3*50 = 250`
- WL-003 adjustments: `-500 + 300 = -200`
- WL-003 final: `50`
- WL-004 final: `5*60 = 300`
- remittance total: `350`

### 3) success screen mismatch

Code part:
- `confirmSettlement()` stores `result.remittance.totalAmount`
- `SettlementReview.tsx` displays that value in success block

So admin approves `$50`, sees `$350` after.  
This could be prevented by:
- frontend pre-submit compare (short-term)
- backend validate request snapshot (proper)
- idempotency + version checks in API contract

### 4) financial harm example

Example:
- manager approval threshold is $1,000
- reviewed preview shows `$950`
- between check and settle, new adjustment +$1,500 added
- backend settles `$2,450`

This is not UX only. Its a control-break in financial approval.

---

# Q3 Predict failure mode

### 1) DB state after remittance create fails

Code part: `settlement.ts` updates worklog status inside loop before `createRemittance`.

So if `createRemittance` throws:
- WL-003 status = `SETTLED`
- WL-004 status = `SETTLED`
- remittance row = none
- paid amount = 0

### 2) frontend after HTTP 500

Code part: `use-settlement.ts` catch block sets error, does not clear `worklogs`.

Example UI:
- error banner: "Settlement failed. Please try again."
- old rows still visible
- confirm button active again

This makes user think "retry should fix it".

### 3) retry result

Code part: `api.ts` route `/api/settlements/run/:userId` returns message if service gives `null`.

Because both worklogs already settled, `getOpenWorkLogsByUser()` returns empty.
So retry response is:
`{ message: "No open worklogs found for this user." }`

### 4) client parsing break

Code part:
- client expects `SettlementResponse` with `remittance` (`api-client.ts`)
- hook reads `result.remittance.id` (`use-settlement.ts`)

But message-only response has no `remittance`, so this throws TypeError.
User sees generic failure again, not true root problem.

### 5) final stuck picture

Example full state:
- DB: worklogs settled, no remittance
- memory Set: contains WL-003 and WL-004
- current tab: stale rows + repeating error
- fresh tab: no open worklogs

Normal flow cant heal this state automatically.
Needs manual DB recovery.

---

# Q4 what happens with this input

### Step 1 POST segment

Code part: `api.ts` POST `/api/worklogs/:workLogId/segments`
- inserts new segment
- calls `db.reopenWorkLog("WL-002")`

So WL-002 is OPEN again.

### Step 2 fetch OPEN logs

Code part: `db.getOpenWorkLogsByUser("USR-001")`

Returns:
- WL-001
- WL-002

### Step 3 amounts in GET handler

Code part: `api.ts` GET `/api/worklogs` does inline sum for segments + adjustments.

Example:
- WL-001 = `(4*75) + (3.5*75) = 562.5`
- WL-002 = `(6*75 + 2*75 + 1.5*75) + (-150) = 562.5`

### Step 4 what admin sees

Code part: `SettlementReview.tsx`
- table rows with `.toFixed(2)`
- footer total from `previewTotal`

Admin sees:
- WL-001 `$562.50`
- WL-002 `$562.50`
- confirm button `$1125.00`

### Step 5 what backend settles

Code part: `settlement.ts` recomputes from DB again.
Because same formula/data path, it also settles:
- WL-001 `562.5`
- WL-002 `562.5`
- remittance `1125`

### Step 6 ledger example

Already existed:
- REM-001 = `450` (January, WL-002 old value)

New:
- REM-002 = `1125`

Total paid = `1575`

Correct total obligation should be:
- WL-001 full `562.5`
- WL-002 prior `450` + only new delta `112.5` = `562.5`
- grand correct = `1125`

Overpayment = `1575 - 1125 = 450`

### Step 7 why matching values is worse here

If preview and execution differ, at least user see warning sign.
Here they match, but both came from same flawed model (recounting already settled value).
So error becomes invisible and looks "valid".

---

# Q5 fix eval

## Fix A use `filterNewSegments`

### 1) what segments pass filter

Code part: `calculations.ts` `filterNewSegments(segments, lastSettledAt)` with strict `>`.

Example for WL-002:
- TS-003 (Jan 12) removed
- TS-004 (Jan 13) removed
- new Feb segment kept

### 2) adjustment still unfiltered issue

Code part:
- proposal filters only segments
- adjustments from `db.getAdjustments()` still all included

Example:
- kept segment value = `112.5`
- old ADJ-001 still applied = `-150`
- final = `-37.5`

So payout wrong (underpayment).

### 3) boundary timestamp example

If `lastSettledAt` is `2025-01-31T18:00:00Z`
and new segment inserted with exact same timestamp value,
strict `>` excludes it.

This is precision/timing dependent, but possible.
Financial result: valid payable work can be missed.

## Fix B frontend pre-flight

### 4) does it fix stale preview from Q2

Mostly yes for that specific path.
Code idea: re-fetch before calling `runSettlement()`.

### 5) can race still happen

Yes.
Between pre-flight GET and POST execution, state can still change.
That is TOCTOU (time-of-check vs time-of-use).
In financial system this window is not safe enough.

### 6) are GET and settlement guaranteed same forever

No, because code is duplicated:
- GET math inline in `api.ts`
- settlement math in `calculateWorkLogAmount()` from `calculations.ts`

Today similar, tomorrow may drift.

### 7) actual root cause and structural fix

Root issue: system doesnt track settlement status on atomic source records (`time_segments`, `adjustments`).

Only worklog-level status (`OPEN/SETTLED`) is too coarse.
When reopened, already-paid records can be re-counted.

Better design example:
- add `settled_remittance_line_item_id` (or equivalent) on segments/adjustments
- settlement query selects only unsettled records
- in one transaction: create remittance, line items, mark those exact records settled
- frontend reviews exact pending item set (or server-generated draft token of those IDs)

Then retry/reopen/timing changes wont double count old records.
