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
