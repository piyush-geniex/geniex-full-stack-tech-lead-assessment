# Solution

## Q1 — The Settlement Contract

### 1. When preview and executed total diverge

The preview is just a snapshot. `useSettlement` polls every 30s (`use-settlement.ts:8,37`); `previewTotal` is reduced from whatever the last poll returned (`use-settlement.ts:64`). Confirm doesn't re-fetch — it POSTs to `/api/settlements/run/:userId` with no body (`api-client.ts:48-56`), and the backend re-reads everything in `runSettlementForUser` (`settlement.ts:25-28`).

Anything written between the last poll and the backend's read causes the two numbers to disagree:

- A new adjustment on a displayed worklog (Q2)
- A new time segment on a displayed worklog
- A previously settled worklog reopened by `api.ts:59` after a segment is added (Q4)
- A concurrent settlement run completing first — execution total is zero

### 2. Success screen shows the server number, silently

`use-settlement.ts:50-53` writes `result.remittance.totalAmount` straight into state, and `SettlementReview.tsx:29` renders it. `previewTotal` is never compared against it. The admin clicks "Confirm Settlement — $50.00" and lands on "$350.00" with no diff and no warning. Same screen shape, different number — easy to miss.

### 3. Retries with no idempotency key

The POST carries only `userId`. The server can't tell a retry from a new request, which produces two ugly cases:

- First run succeeded, response was lost. Retry sees `[]` from `getOpenWorkLogsByUser` and returns `{ message: "No open worklogs..." }`. The frontend then reads `result.remittance.totalAmount` on a payload with no `remittance` field — TypeError. The admin can't tell whether they paid once, twice, or zero times.
- First run failed mid-loop (Q3). On retry the worklogs are already SETTLED, so `getOpenWorkLogsByUser` also returns `[]` and there's no path back to them.

`settledWorkLogIds` (`settlement.ts:8`) doesn't really help. It's per-process and in-memory, so it doesn't survive restarts or work across replicas. It also blocks recovery — if you reopen a stuck worklog from the Q3 state on the same process, the Set still has the ID and the retry skips it. The check-then-add isn't a lock, so it doesn't even prevent in-process double processing under concurrency.

### 4. What a robust contract looks like

The frontend should send the worklog IDs and amounts the admin actually approved, plus an idempotency key. The backend looks the key up first; if a remittance already exists for it, return that. Otherwise re-fetch, recompute, and reject with `409` if any amount differs from the approved one. On agreement, do the writes in one transaction with `SELECT ... FOR UPDATE` on the worklogs.

Retries reuse the same idempotency key. The in-memory Set goes away. Durable state lives in the DB.

UI: on `409`, reload and re-prompt — don't silently proceed. On success, show approved-vs-executed.

The deeper change underneath this is recording *which* segments and adjustments a remittance settled, at line-item grain, so reopen-and-recompute can exclude them. That's Q5.

---

## Q2 — Trace the State

### 1. Local state at click time

The poll hasn't fired since ADJ-004 was inserted, so the hook still has the previous snapshot:

- WL-003: $250 segments + (−$500 adjustment) = **−$250**
- WL-004: $300 segments, no adjustments = **$300**

`previewTotal` = $50 (`use-settlement.ts:64`). The button still reads "Confirm Settlement — $50.00".

### 2. What the backend computes

`runSettlementForUser("USR-002")` re-reads everything. WL-003's adjustments now include both ADJ-002 (−$500) and ADJ-004 (+$300):

- WL-003: 250 + (−500 + 300) = **$50**
- WL-004: **$300**
- Remittance total: **$350**

### 3. What the admin sees, and where this could have been caught

The success screen renders `result.remittance.totalAmount` (`use-settlement.ts:51`, `SettlementReview.tsx:29`) — **$350.00** — for an admin who approved $50.00. No comparison, no warning.

Places this could have been caught:

- After `runSettlement`, compare `result.remittance.totalAmount` to `previewTotal` and warn on mismatch. Both values are in the hook.
- The success screen could show approved-vs-executed.
- The POST could carry the worklog IDs and the amounts the admin approved, and the server could reject with `409` on mismatch. Right now the body is empty.

### 4. UX problem, or actual harm?

Not just UX. Q2's specific numbers happen to land in a benign place — ADJ-004 is a corrective reversal, so $350 is arguably "correct" in domain terms. But the mechanism is content-blind. Same path, opposite direction, real harm.

Example: a clean preview shows $1,200 for a freelancer. Between poll and click, another operator inserts a +$50,000 adjustment — fat-fingered the worklog ID. The admin clicks "Confirm Settlement — $1,200.00" and the backend writes a remittance for $51,200.00. Had the admin seen $51,200 on the button, they'd have stopped and traced the typo. Instead the system treats their approval of $1,200 as approval of whatever the DB says when the POST lands.

---

## Q3 — Predict the Failure Mode

### 1. Database state after the throw

The loop in `settlement.ts:20-39` does, per worklog: compute amount, push line item to a local array, then `updateWorkLogStatus(..., "SETTLED", now)` and `settledWorkLogIds.add(...)`. Both worklogs go through this, then `createRemittance` (`settlement.ts:41`) throws.

So:

- WL-003: `SETTLED`, `last_settled_at = <now>`
- WL-004: `SETTLED`, `last_settled_at = <now>`
- No remittance, no line items
- Bob has been paid **$0** even though both worklogs are marked paid

That's what "update status as the first write" gets you when status and the durable record of payment aren't in the same transaction.

### 2. What the admin sees

The handler returns `500`. `api-client.ts:54` throws on `!res.ok`. `use-settlement.ts:57` catches it: `setError("Settlement failed. Please try again.")`, `isSettling = false`. Worklogs are not cleared (only the `try` branch does that at line 56).

The admin is still on the review screen with the same WL-003/WL-004 table and the same $50.00 button, plus a red "Settlement failed. Please try again." banner. Nothing indicates anything was written. The natural next move is exactly what the message asks for: click Confirm again.

### 3. The retry response

`runSettlementForUser` runs again. `getOpenWorkLogsByUser` filters on `status = 'OPEN'`; both worklogs are SETTLED, so it returns `[]`. The early return at `settlement.ts:13-15` fires, the engine returns `null`, and the route hits the `if (!remittance)` branch: `200 { message: "No open worklogs found for this user." }`.

### 4. The frontend on that response

`api-client.ts:54-55` — `res.ok` is true, so no throw; it returns the parsed JSON, which has no `remittance` field. Then `use-settlement.ts:50-53` reads `result.remittance.id` and throws a TypeError. Caught by the same `catch` at line 57, which sets the same generic error. Same screen, same banner, same button. Click again, identical result.

### 5. The compound state

- **DB:** WL-003 and WL-004 SETTLED. No Bob remittance. Bob paid $0.
- **In-memory:** `settledWorkLogIds = {"WL-003", "WL-004"}`. Never cleared.
- **This admin's screen:** review with stale worklogs, $50 preview, "Settlement failed" banner — no actionable signal.
- **A fresh `SettlementReview` for Bob:** `getOpenWorkLogsByUser` returns `[]`, screen shows "No open worklogs to settle." Looks fully settled.

Can Bob's worklogs be settled through normal operation? No. Every path is blocked:

- `getOpenWorkLogsByUser` filters by status.
- Manually flipping the rows back to `OPEN` doesn't help on this process either — `settledWorkLogIds.has(...)` is checked before any DB read (`settlement.ts:21-23`), and both IDs are in the Set. The "fast-path guard against double-payment" is doing the opposite of what its comment claims: blocking a worklog that was never paid.
- The reopen-via-segment path (`api.ts:59`, `db.reopenWorkLog`) flips status to `OPEN` but the Set still skips them.

Recovery needs both a DB write to flip status back to `OPEN` and clearing the in-memory Set, which in practice means a server restart. Then a fresh settlement run prices Bob correctly — but only because nothing partial was recorded in the first place.

---

## Q4 — What Happens With THIS Input?

### Step 1 — The POST

`api.ts:39-65`. The new segment is inserted (via a fresh `pg.Pool` instantiated per request at `api.ts:44-48` — leaks connections, but the insert works). Then `db.reopenWorkLog("WL-002")` (`api.ts:59`) flips status to `OPEN`. `last_settled_at` stays at `'2025-01-31T18:00:00Z'`. WL-002 is now OPEN.

### Step 2 — Review screen

`fetchWorklogs("USR-001", "OPEN")` → `GET /api/worklogs?userId=USR-001&status=OPEN`. `db.getOpenWorkLogsByUser` already filters on `status = 'OPEN'` (`db.ts:22`); the URL's `status` param is re-applied at `api.ts:18` and matches as well. Both **WL-001** and **WL-002** are returned.

### Step 3 — Amounts in the GET handler

- **WL-001:** TS-001 (4×75 = 300) + TS-002 (3.5×75 = 262.50). No adjustments. **$562.50**.
- **WL-002:** TS-003 (6×75 = 450) + TS-004 (2×75 = 150) + new segment (1.5×75 = 112.50) = $712.50. ADJ-001 = −$150. **$562.50**.

### Step 4 — Render

| WorkLog | Task | Amount |
|---|---|---|
| WL-001 | API Integration | $562.50 |
| WL-002 | Bug Fix Sprint | $562.50 |

`previewTotal` = $1,125.00. Button: "Confirm Settlement — $1,125.00".

### Step 5 — Settlement execution

`runSettlementForUser("USR-001")` re-queries the same way (`getOpenWorkLogsByUser`, `getTimeSegments`, `getAdjustments`, `calculateWorkLogAmount`). Same amounts: WL-001 = $562.50, WL-002 = $562.50, total = **$1,125.00**. `createRemittance("USR-001", 1125)` creates REM-002 (PENDING). Both worklogs are now SETTLED.

### Step 6 — The ledger

- REM-001 (Jan): **$450.00** (COMPLETED)
- REM-002 (Feb): **$1,125.00** (PENDING)
- Total paid: **$1,575.00**

What Alice should have been paid in total (all segments at rate, minus adjustments):

- Segments: 300 + 262.50 + 450 + 150 + 112.50 = $1,275.00
- Adjustments: −$150.00
- Correct total: **$1,125.00**

Overpayment: **$450.00**.

That $450 is exactly the WL-002 portion already paid in January (TS-003 + TS-004 + ADJ-001 = $450). When `api.ts:59` reopened WL-002, the next settlement recomputed it from scratch — old segments and old adjustment included — and paid for them all over again.

### Step 7 — The silent agreement

Both preview and executed total agree at $1,125.00. The admin reviewed a number that matches what got written. No divergence anywhere on screen.

This is worse than Q2. In Q2 the divergence was at least potentially observable — a careful admin reading the success screen could have noticed. Here both layers compute the same wrong number with the same wrong logic, so there's nothing to notice. The UI is consistent, the totals match, the success screen confirms exactly what was approved, and the bank account is wrong.

The signal the admin loses is the divergence between approved and executed. In this scenario it's a degenerate $0 — and that's exactly what makes the bug invisible from the UI.

---

## Q5 — Fix Evaluation

### Fix A — `filterNewSegments`

**1.** `worklog.lastSettledAt = "2025-01-31T18:00:00Z"`. Strict `>`:

- TS-003 (Jan 12) — discarded
- TS-004 (Jan 13) — discarded
- New segment (Feb) — kept

`newSegments` = [new segment].

**2.** `filterNewSegments` only filters segments. ADJ-001 (−$150, Jan 30) is still in `adjustments`:

- segments: 1.5 × 75 = $112.50
- adjustments: −$150
- WL-002 amount: 112.50 − 150 = **−$37.50**

ADJ-001 was already applied in January (it's part of the $450 net). Applying it again double-deducts. Alice is now underpaid by $150 — Fix A turns a $450 overpayment into a $150 underpayment. Not correct.

**3.** `>` excludes any segment whose `createdAt` exactly equals `lastSettledAt`. The most plausible setup is a segment inserted at the same instant the settlement run records its `last_settled_at` (`settlement.ts:36` calls `new Date().toISOString()`, ms precision). Rare per event, but inevitable at scale.

Financial impact: the segment is permanently invisible to settlement. Never paid. Per occurrence the dollar amount may be small, but the loss is silent — no error, no log, no row that says "we lost this." It just doesn't appear in any remittance.

### Fix B — Pre-flight validation

**4.** Yes, for Q2 specifically. ADJ-004 was added before the click; the pre-flight `fetchWorklogs` sees it, totals diverge by $300, the warning fires, settlement doesn't run.

**5.** The data can still change between the pre-flight call and the backend's `runSettlementForUser`. The window is the post-validation RTT plus the backend's re-query time — small, but not zero. This is a TOCTOU (time-of-check-to-time-of-use) bug. "Small enough to ignore" is the wrong frame for a financial flow: at scale it will hit. The window is open as long as the check and the use are separate operations without a lock.

**6.** Not guaranteed. Both paths read from `db.getTimeSegments` and `db.getAdjustments`, but the math is re-implemented, not shared:

- `api.ts:23-27` inlines the reduce.
- `settlement.ts:28` calls `calculateWorkLogAmount` from `calculations.ts`.

When both paths see identical data and the math hasn't drifted, they agree. The moment anyone touches one without the other (rounding, fees, caps), pre-flight passes while the executed total disagrees, and Fix B is silently useless.

This is sharper with Fix A applied: settlement filters via `filterNewSegments`, the GET handler does not. Pre-flight compares GET-total to GET-total (both $562.50 for WL-002) and is happy; the actual settlement writes a different number (−$37.50). The two fixes together are incompatible — Fix B verifies a number Fix A's backend then ignores.

### Root cause

**7.** The fundamental flaw is in the data model. The system records that a worklog was settled (`status`, `last_settled_at`), but **not which segments and adjustments were paid**. `remittance_line_items` carries `(remittance_id, work_log_id, amount)` — no link to the underlying ledger entries.

When a worklog is reopened, the only way to ask "what's still owed?" is to recompute from current state and try to subtract the past with a timestamp heuristic. That heuristic is broken in every direction: it doesn't filter adjustments (Fix A's bug), the strict `>` loses boundary records, and any later edit of historical data is silently re-priced.

The structural change:

- **Data model:** record the specific segment IDs and adjustment IDs each remittance settled. Either join tables (`remittance_segments`, `remittance_adjustments`) or a `settled_at_remittance_id` foreign key on the source rows. Optionally make those rows immutable once referenced — corrections become new, signed adjustment entries rather than edits.
- **Backend:** settlement excludes any segment or adjustment that already has a `settled_at_remittance_id`. No timestamp heuristic. Reopen-and-add is safe because new entries are unsettled by definition.
- **Frontend:** the review screen shows the per-line breakdown of what's being paid this run — e.g. "WL-002: previously settled $450 in REM-001, new this run: $112.50." The admin sees the basis for the number, not just a recomputed total that conceals what was already paid.

With that in place, no segment or adjustment can ever be double-counted, "settled vs. unsettled" is a property of each ledger entry rather than a derived state of the worklog, and both Fix A and Fix B become unnecessary.
