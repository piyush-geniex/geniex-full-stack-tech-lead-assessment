# Answers

## Q1. Architecture

1. Concrete divergence scenarios in the gap between review and POST:
  - **New open worklogs appear after review**: the UI snapshot comes from `fetchWorklogs(userId, "OPEN")`, but `runSettlementForUser` re-queries open worklogs at execution time. Any newly created OPEN worklog after review can be included in the backend settlement even though the admin never saw it.
  - **A reviewed worklog changes before execution**: time segments or adjustments can be added/edited after the UI preview. `previewTotal` is based on `wl.amount` returned earlier, but backend recomputes from `calculateWorkLogAmount(segments, adjustments)` at settlement time, so amounts can increase/decrease.
  - **A reviewed worklog is closed/settled elsewhere before execution**: another admin, scheduled job, or process can settle/update status in the time window. UI still shows it, but backend query may no longer include it.
  - **Polling freshness race**: `useSettlement` polls every 30s, so the screen can still be stale between polls when user clicks confirm; backend executes on current DB state, not that stale client view.
  - **Cross-process memory guard mismatch**: if multiple backend instances/processes exist, the in-memory `Set` is not shared, so one instance may include/exclude different items than expected from what the reviewer saw.
2. Trace + UX consequence:
  - In `use-settlement.js`, `previewTotal` is derived from client `worklogs`.
  - On confirm, `runSettlement(userId)` is called; then `settlementResult` is set from `result.remittance.totalAmount`.
  - In `SettlementReview.jsx`, once `settlementResult` exists, UI switches to success state and renders `settlementResult.totalAmount` only.
  - **UX consequence**: there is no explicit mismatch warning or comparison (`previewTotal` vs executed total). Admin sees a successful amount, but no direct signal that executed settlement may differ from what was reviewed.
3. Missing contract fields + retry behavior:
  - **Problem class**: non-idempotent "fire-and-recompute" command. Retries can execute against a changed open-worklog set and produce different outputs, duplicate or partial effects, and ambiguity about whether the first attempt succeeded.
  - **Without idempotency key**: client cannot safely distinguish "timed out but committed" vs "did not run"; retry can trigger another settlement attempt with different data.
  - `**settledWorkLogIds` impact**:
    - **Helps a bit** only within a single process lifetime for exact same worklog IDs.
    - **Does nothing** across process restarts/deploys/multi-instance setups (Set is volatile and local).
    - **Can hurt correctness/auditability** because it is outside durable transactional state; behavior depends on runtime memory, not persisted contract semantics.
4. Robust settlement contract (end-to-end):
  - **Frontend should send**:
    - `userId`
    - explicit `worklogIds[]` selected/reviewed
    - reviewed amount per worklog (or hash/fingerprint of reviewed snapshot)
    - `previewTotal`
    - `idempotencyKey` (UUID) for safe retries
    - optional `reviewedAt`/version metadata (optimistic concurrency)
  - **Backend should validate before execution**:
    - all requested worklogs exist, belong to user, and are still OPEN
    - no extra worklogs are implicitly added
    - recomputed per-worklog amounts match reviewed payload (or reject with conflict and return diff)
    - request with same `idempotencyKey` returns original result, not re-execution
    - execute status changes + remittance + line items in one DB transaction for atomicity
  - **Retry handling**:
    - store idempotency key + canonical response/result status in durable store
    - duplicate key returns same response body and HTTP status
    - if first attempt is in progress, return "processing" state tied to same key
    - client retries with same key until terminal response, never generating a new key for same user action

---

## Q2. Trace the state

1. **Local state without a poll:** `worklogs` is still whatever `loadWorklogs` last wrote—two rows for Bob: WL-003 with `amount` **−250.00** and WL-004 with **300.00** (from the prior `GET /api/worklogs` response). `previewTotal` is still **50.00**. In this repo the button label is built in `client/src/SettlementReview.jsx` as ``Confirm Settlement - $${previewTotal.toFixed(2)}`` (hyphen, not an em dash).

2. **Request path and backend math:** `confirmSettlement` → `runSettlement(userId)` → `POST /api/settlements/run/:userId` → `settlementEngine.runSettlementForUser` → `db.getOpenWorkLogsByUser`, then for each worklog `getTimeSegments`, `getAdjustments`, `calculateWorkLogAmount`. With ADJ-004 (+300) added, WL-003: segment total \(2×50 + 3×50 = 250\), adjustments \(-500 + 300 = -200\), so **\(250 - 200 = 50.00\)**. WL-004 unchanged: **300.00**. Remittance **totalAmount = 50 + 300 = 350.00**.

3. **Success screen:** `use-settlement.js` sets `settlementResult.totalAmount` from `result.remittance.totalAmount`. The success branch in `SettlementReview.jsx` renders **`$350.00`**, not the **$50.00** reviewed. **No in-app signal** compares preview vs executed; the only clue is the surprise jump in the success line. This could be **caught or prevented** by: sending an explicit reviewed snapshot (worklog IDs + expected amounts + hash) in the POST and having the backend reject on mismatch; optimistic concurrency (`expectedVersion` / `reviewedAt`); or at minimum surfacing both numbers and a diff when they differ.

4. **Not just UX:** **Financial harm** is possible whenever the admin’s mental model matches the stale total. Example: finance approved a **$50** net payout for Bob this period; the admin believes the corrective ADJ-004 already brought WL-003 to a small net and the batch is “safe.” If they had seen **$350** (WL-003 now +50 and WL-004 +300), they might have **held** the run pending manager sign-off. Executing at **$350** overspends relative to the approved **$50** preview and can breach per-contract caps or client billing assumptions.

---

## Q3. Predict the failure

1. **Database after `createRemittance` throws:** In `server/settlement.js`, `updateWorkLogStatus` ran for both worklogs **before** `createRemittance`. So **WL-003 and WL-004 are `SETTLED`** with `last_settled_at` set. **No remittance row** was inserted—the failure happened there. **Bob has not been paid through this system** for that run: there is no remittance and no line items, even though the worklogs are closed.

2. **Frontend on 500:** `runSettlement` uses `fetch`; a 500 makes `res.ok` false, so `runSettlement` **throws**. `use-settlement.js`’s `catch` sets **`error` to `"Settlement failed. Please try again."`** and **`isSettling` to false**. **`setWorklogs([])` is not called** (it only runs in the success path). The admin still sees the **review table** with the **same cached worklogs** and the error banner—so the UI implies “try again,” even though the server already settled those rows.

3. **Retry:** `db.getOpenWorkLogsByUser` only returns rows with **`status = 'OPEN'`**, so it returns **an empty array**. `runSettlementForUser` hits `if (worklogs.length === 0) return null`. **`server/api.js`** maps that to **HTTP 200** with body **`{ message: "No open worklogs found for this user." }`** (no `remittance` key). The frontend receives JSON successfully (no throw from `fetch`).

4. **UI after retry:** `runSettlement` returns the parsed JSON. **`result.remittance` is missing/falsy**, so `use-settlement.js` takes the branch `if (!result.remittance)` and **`setError(result.message || ...)`**—it does **not** read `result.remittance.totalAmount`. The admin sees the **error message** (e.g. “No open worklogs found for this user.”), **not** a crash. They still have **stale OPEN-looking rows** in local state until the next successful `loadWorklogs` (poll or refresh).

5. **Compound state:**
   - **Database:** WL-003 and WL-004 **SETTLED**; **no remittance** for this failed run.
   - **In-memory:** `settledWorkLogIds` contains **`"WL-003"`** and **`"WL-004"`** (same Node process).
   - **Frontend:** Error text + **out-of-date worklog list** until refetch shows empty OPEN set.
   - **Fresh `SettlementReview`:** New load gets **no OPEN worklogs** for Bob—**empty review** or “no open worklogs.”
   - **Recovery:** Normal settlement **cannot** pay those worklogs again while they stay SETTLED without remittance. Recovery needs **operational repair**: e.g. reopen worklogs (and clear or correct `last_settled_at`), create remittance/line items manually, or run a compensating data fix—plus ideally **transactional settlement** (remittance + status in one DB transaction) and **idempotency** so partial failure and retries are safe.

---

## Q4. trace the input

**Step 1 — POST segment:** `server/api.js` calls `db.addTimeSegment` then **`db.reopenWorkLog(workLogId)`**, which sets **`status = 'OPEN'`**. So **WL-002 is OPEN** after the new segment (it was SETTLED in seed).

**Step 2 — GET open worklogs:** `getOpenWorkLogsByUser('USR-001')` returns **WL-001** and **WL-002** (both OPEN), subject to `maxWorkLogsPerBatch` in config (seed-sized data fits).

**Step 3 — Amounts (same formulas as `server/api.js`):**

- **WL-001:** TS-001 \(4×75 = 300\), TS-002 \(3.5×75 = 262.50\) → segment total **562.50**, no adjustments → **562.50**.
- **WL-002:** TS-003 \(450\), TS-004 \(150\), new segment \(1.5×75 = 112.50\) → segments **712.50**; ADJ-001 **−150** → **562.50**.

**Step 4 — Review UI:** Table shows **WL-001 $562.50**, **WL-002 $562.50**. **`previewTotal` = 1125.00**. Confirm button: **“Confirm Settlement - $1125.00”** (see `SettlementReview.jsx`).

**Step 5 — Settlement:** `settlement.js` uses the same **`getTimeSegments`**, **`getAdjustments`**, and **`calculateWorkLogAmount`** as the GET handler—**same amounts**: **562.50 + 562.50 = 1125.00** remittance total.

**Step 6 — Ledger arithmetic:**

| Item | Amount |
|------|--------|
| REM-001 (January, COMPLETED) | **450.00** |
| REM-002 (February, PENDING) | **1125.00** |
| **Total paid (two remittances)** | **1575.00** |

**Correct life-to-date owed to Alice** (all current segments and adjustments, no double counting): WL-001 **562.50** + WL-002 **562.50** = **1125.00**.

**Overpayment:** \(1575 - 1125 =\) **450.00** (exactly the January WL-002 payout counted again because the February run recomputes the **full** worklog, including segments already covered by REM-001).

**Step 7 — Why matching preview + execution is worse here:** A **mismatch** would at least **surface an anomaly** (stale UI, wrong expectation). When both show **1125.00**, the admin gets **no warning** that the system is **re-settling already-settled labor** on WL-002. The lost signal is: **“this remittance includes value that was already paid in REM-001.”** The UI and API both treat “OPEN worklog” as “pay 100% of derived amount,” with **no linkage to prior remittance line items or settled segment windows.**

---

## Q5. evaluate the fix

1. **Fix A — which segments:** With `lastSettledAt = 2025-01-31T18:00:00Z`, `filterNewSegments` keeps segments whose `createdAt` is **strictly after** that instant. **Discarded:** TS-003 (Jan 12), TS-004 (Jan 13). **Kept:** the **February** segment only (created after Jan 31).

2. **Adjustments unfiltered:** `calculateWorkLogAmount(newSegments, adjustments)` = segment total **112.50** (new segment only) **+ ADJ-001 (−150)** = **−37.50**. That is **not** correct pay for incremental work: **−150** was already part of the January **$450** remittance. Filtering segments without **also** attributing or excluding adjustments that were already settled **under-pays or misstates** the true delta (here, the fair incremental amount is **+112.50** for the new segment alone, not **−37.50**).

3. **Strict `>` boundary:** Any segment (or clock skew) where **`createdAt` equals `lastSettledAt`** is **dropped**. Example: a segment inserted in the **same transaction or second** as settlement completion, or backfilled rows sharing the settlement timestamp. **Impact:** that segment’s dollars are **never** picked up in a later run → **underpayment** until manual fix. Likelihood rises with automated pipelines; financial impact is **unbounded** per missed segment.

4. **Fix B vs Q2:** **Yes**, if the pre-flight `fetchWorklogs` runs **after** ADJ-004 exists, **`freshTotal` ≠ `previewTotal`**, the handler **blocks** settlement and refreshes the table—so the stale **$50** vs **$350** case is **caught** *if* the refetch sees the new adjustment.

5. **Gap after pre-flight:** Data can still change **between** the pre-flight GET and **`runSettlement`**. That is a **time-of-check to time-of-use (TOCTOU)** / **check-then-act** race. The window is smaller but **not zero**; for money movement, “small” is not a substitute for a **server-side atomic contract** (version, idempotency key, or DB constraint).

6. **GET vs settlement parity (this repo):** In `server/api.js` and `server/settlement.js`, amounts both come from **`calculateWorkLogAmount`** after **`getTimeSegments`** and **`getAdjustments`**—**same code path**, so for a **consistent DB snapshot** they **match**. They are **not** guaranteed to match across time without a **single transactional read** or an explicit **snapshot** in the request.

### Answer (Root cause)

7. **Fundamental flaw:** The system **never durably records which economic inputs** (each **time segment** and **adjustment**, or explicit **line items**) were **included in which remittance**. Reopening a worklog and recomputing **`sum(segments) + sum(adjustments)`** has **no ledger link** to prior payouts, so **double counting** is a **data-model gap**, not just a bug in filters.

**Structural change:** Introduce **immutable settlement attribution**, for example: `remittance_line_items` (or join tables) that reference **segment IDs / adjustment IDs** (or “settlement windows”), mark inputs as **settled** with **`settledAt` / `remittanceId`**, and compute **only unsettled** inputs—or store **approved deltas** with **idempotency keys**. **Backend:** settle inside **transactions**; validate **exact set + amounts** from the client or from DB locks. **Frontend:** send **explicit intent** (selected IDs, expected totals, idempotency key); show **reconciliation** against prior remittances. That way **no segment or adjustment** can pay out twice regardless of polling, retries, or timing.

---
