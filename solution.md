# Solution

---

## Q1: Design Choices — The Settlement Contract

### 1. When will the review screen and the backend diverge?

There's a window between when the frontend fetches worklogs (`useEffect` → `fetchWorklogs`) and when the admin finally clicks Confirm. Anything that touches the database in that gap will cause the backend's settlement numbers to differ from what the admin saw. Here are concrete scenarios:

**New adjustment or segment added to an existing worklog.** Say another admin adds a corrective adjustment to one of the worklogs the first admin is currently reviewing. The backend calls `calculateWorkLogAmount` fresh from the database, so it picks up the new adjustment. The frontend is still showing the old total from the last fetch (or last 30-second poll, whichever came later).

**A previously-settled worklog gets reopened.** A freelancer submits a late time segment via `POST /api/worklogs/:workLogId/segments`. The handler in `api.ts` inserts the segment and calls `db.reopenWorkLog()`, flipping the worklog's status back to `OPEN`. The backend's `getOpenWorkLogsByUser` now returns a worklog that the admin's review screen never showed, it wasn't OPEN when the frontend last fetched.

**A concurrent settlement run processes the same user.** Another admin (or the batch endpoint `POST /api/settlements/run`) settles the same user's worklogs while the first admin is still staring at the review screen. Those worklogs are now `SETTLED`. The backend finds fewer or zero OPEN worklogs when the first admin clicks Confirm. The settled amount will be less than what was previewed, or the backend may return null entirely.

### 2. Does the admin have any signal when numbers diverge?

No. I traced this end to end. The success screen in `SettlementReview.tsx` renders `settlementResult.totalAmount`, which comes from the backend response:

```tsx
setSettlementResult({
  remittanceId: result.remittance.id,
  totalAmount: result.remittance.totalAmount,
});
```

And the component renders it directly:

```tsx
<p>
  Remittance <strong>{settlementResult.remittanceId}</strong> created
  for <strong>${settlementResult.totalAmount.toFixed(2)}</strong>
</p>
```

There's no comparison between this number and the `previewTotal` that the admin reviewed. No diff, no warning, no audit trail of "you approved X but we settled Y." The button label showed `previewTotal`, the success screen shows `totalAmount`, and the admin has to notice the discrepancy from memory alone. In practice, they won't.

### 3. What problems does the lack of idempotency create?

The `POST` carries nothing no worklog IDs, no amounts, no idempotency key. If the request is retried (browser retry on timeout, load balancer retry, user double-clicking despite the `isSettling` guard), a few things can happen:

If the first request fully succeeded and worklogs are now `SETTLED`, the retry calls `getOpenWorkLogsByUser`, gets back an empty list, and the handler returns `{ message: "No open worklogs found for this user." }` with no `remittance` field. The frontend's `runSettlement` in `api-client.ts` tries to access `result.remittance.totalAmount`, which throws a `TypeError` because `remittance` is `undefined`. The admin gets the generic "Settlement failed" error even though the settlement actually worked.

If the first request partially succeeded (worklogs marked SETTLED but `createRemittance` threw), the retry hits the same dead end no OPEN worklogs, same crash, same confusing error. Now we're in the worst spot: worklogs are stuck as SETTLED with no remittance record.

The `settledWorkLogIds` Set helps in one narrow case: if the retry happens before the DB status updates are visible (transaction isolation delay) and hits the same process, the Set will skip those worklogs. But this is a fragile guard — it doesn't survive server restarts, doesn't work across multiple server instances, and actually hurts in the reopening case because it may skip worklogs that are legitimately OPEN again.

### 4. What would a robust settlement contract look like?

The frontend should send the worklog IDs being settled, the expected amounts for each, and a client-generated idempotency key (a UUID). Something like:

```json
{
  "idempotencyKey": "550e8400-e29b-41d4-a716-446655440000",
  "worklogIds": ["WL-003", "WL-004"],
  "expectedTotal": 350.00
}
```

The backend should:
1. Check the idempotency key first. If it's been seen before, return the cached result immediately.
2. Verify every submitted worklog ID is still `OPEN`.
3. Recalculate amounts from the database and compare against the client's expected total. If they diverge beyond a tolerance, reject the request with a clear error telling the admin to re-review.
4. Wrap all write status updates, remittance creation, and line items in a single database transaction. If anything fails, everything rolls back. No partial state.
5. Store the idempotency key with the remittance for deduplication.

This way retries are safe, partial failures can't leave orphaned state, and the admin's approval is validated against reality before anything executes.

---

## Q2: Trace the State

### 1. What does the component still show?

The 30-second poll hasn't fired, so the component is still holding the data from the initial `fetchWorklogs` call. Nothing has changed in local state:

- WL-003 amount: -$250.00 (segments: 2×$50 + 3×$50 = $250, adjustment: -$500)
- WL-004 amount: $300.00 (segments: 5×$60 = $300)
- `previewTotal` = $50.00
- The confirm button still reads: "Confirm Settlement $50.00."

The admin has no idea ADJ-004 exists.

### 2. What does the backend compute?

When the admin clicks Confirm, `runSettlementForUser("USR-002")` fires. It fetches fresh data from the database, which now includes ADJ-004.

For WL-003:
- Segments: TS-005 (2 × $50 = $100) + TS-006 (3 × $50 = $150) = $250
- Adjustments: ADJ-002 (−$500) + ADJ-004 (+$300) = −$200
- `calculateWorkLogAmount` = $250 + (−$200) = **$50**

For WL-004:
- Segments: TS-007 (5 × $60 = $300)
- No adjustments
- `calculateWorkLogAmount` = **$300**

Total remittance = $50 + $300 = **$350.00**

### 3. What does the admin see on the success screen?

The success screen shows `settlementResult.totalAmount` = **$350.00**. The admin reviewed and approved $50.00. That's a $300 discrepancy and there's absolutely nothing in the code to surface it.

Where could it have been caught? Honestly, at multiple points:

- `use-settlement.ts` could re-fetch before calling `runSettlement` and compare totals (though the frontend AGENTS.md discourages this pattern).
- The confirm action could send the expected total and worklog IDs so the backend can validate them.
- `settlement.ts` could accept and check expected amounts before executing.

None of these checks exist today. The frontend "trusts the backend" and the backend doesn't know what the admin reviewed.

### 4. Can this cause financial harm?

Absolutely, this isn't just a cosmetic issue. Here's a realistic scenario that shows why:

An admin sees Bob's settlement at $50.00, it's small, routine, and they approve without much thought. But between page load and clicking Confirm, someone inserts a fraudulent (or just premature, un-audited) adjustment of +$25,000 on WL-003. The backend settles for $25,050. The admin authorized $50. They never reviewed or approved the $25,000 portion.

The admin would have absolutely refused to click Confirm if they'd seen the real number. They might have flagged the suspicious adjustment for review, escalated it, or at minimum paused to understand it. Instead, the money goes out the door because the system treated the admin's click as blanket approval for whatever the backend computed, not for what was actually shown on screen.

---

## Q3: Predict the Failure Mode

### 1. Database state after the crash

The settlement loop ran to completion, both worklogs were processed:
- WL-003: status = **SETTLED** (updated by `db.updateWorkLogStatus` on line 33 of `settlement.ts`)
- WL-004: status = **SETTLED** (same)

Then `db.createRemittance` threw a connection timeout. So:
- **No Remittance record** exists in the database
- **No RemittanceLineItems** exist (they come after `createRemittance`)
- Bob has been paid **$0**, his worklogs are locked as SETTLED, but there's no payment record anywhere

This is a classic partial-failure scenario caused by the lack of a database transaction.

### 2. What does the admin see?

The `POST` returns a 500. In `use-settlement.ts`, the `catch` block runs:
- Sets `error` to "Settlement failed. Please try again."
- Sets `isSettling` to `false`

Crucially, `setWorklogs([])` is inside the `try` block (only executes on success), so the worklogs list is **not cleared**. The `settlementResult` is never set either.

The admin sees the error banner at the top, the original worklogs table still showing WL-003 and WL-004, and the Confirm button is re-enabled. The natural thing to do is click Confirm again, exactly what the error message suggests.

### 3. What happens on retry?

The admin clicks Confirm. `runSettlementForUser("USR-002")` runs again.

`db.getOpenWorkLogsByUser("USR-002")` queries for `status = 'OPEN'`. Both WL-003 and WL-004 are `SETTLED` now. The query returns an empty array.

`worklogs.length === 0`, so the function returns `null`.

In `api.ts` (line 85–87), when `remittance` is null, the handler responds with:
```json
{ "message": "No open worklogs found for this user." }
```
HTTP status 200.

### 4. What breaks on the frontend?

The response is a 200 (so `res.ok` is true), meaning `runSettlement` in `api-client.ts` doesn't throw. It parses the JSON and returns `{ message: "No open worklogs found for this user." }`.

Back in `use-settlement.ts`, line 51 tries `result.remittance.id`. But `result.remittance` is `undefined` the response doesn't have that field. This throws a **TypeError**: `Cannot read properties of undefined (reading 'id')`.

The `catch` block catches it and sets `error: "Settlement failed. Please try again."` The admin sees the same error banner again. They're stuck in a loop, clicking Confirm keeps producing the same error.

### 5. The compound state

After the retry, here's the full picture:

**Database:** WL-003 and WL-004 are both SETTLED. No Remittance exists. No line items. Bob is owed money but has no payment record.

**In-memory:** `settledWorkLogIds` contains "WL-003" and "WL-004". Even if we somehow got the worklogs back to OPEN, the in-memory Set would skip them (until the server restarts).

**Current admin's screen:** Error banner saying "Settlement failed. Please try again." The stale worklogs are still displayed, giving the impression they can be re-settled. They can't.

**A new admin opening SettlementReview for Bob:** `fetchWorklogs("USR-002", "OPEN")` returns nothing. They see "No open worklogs to settle." Bob looks all clear, which is the opposite of reality.

**Can Bob's worklogs ever be settled normally?** No. They're stuck. The system thinks they're settled (status = SETTLED) but there's no payment. Recovery requires manual database intervention; someone has to run `UPDATE work_logs SET status = 'OPEN' WHERE id IN ('WL-003', 'WL-004')` and restart the server to clear the in-memory Set. There's no admin UI or API endpoint for this. It's a data rescue operation.

---

## Q4: What Happens With THIS Input?

### Step 1 — The POST

`POST /api/worklogs/WL-002/segments` with `{ hours: 1.5, ratePerHour: 75, description: "Additional edge case fixes" }`.

The handler in `api.ts` (line 39–65):
1. Inserts a new time segment for WL-002 (1.5 hrs × $75)
2. Calls `db.reopenWorkLog("WL-002")`

Looking at `reopenWorkLog` in `db.ts`: it just does `UPDATE work_logs SET status = 'OPEN' WHERE id = $1`. It doesn't touch `lastSettledAt`.

So WL-002's status is now **OPEN**, and `lastSettledAt` is still `'2025-01-31T18:00:00Z'`.

### Step 2 — The review screen

An admin opens SettlementReview for Alice (USR-001). `fetchWorklogs("USR-001", "OPEN")` hits `db.getOpenWorkLogsByUser("USR-001")`, which queries `WHERE user_id = 'USR-001' AND status = 'OPEN'`.

Two worklogs match:
- **WL-001**: API Integration (was always OPEN)
- **WL-002**: Bug Fix Sprint (just reopened)

### Step 3 — Amount calculation

The GET handler in `api.ts` computes amounts inline for each worklog.

**WL-001:**
- TS-001: 4 × $75 = $300.00
- TS-002: 3.5 × $75 = $262.50
- No adjustments
- **Amount: $562.50**

**WL-002** (this is the critical one, includes ALL segments, old and new):
- TS-003: 6 × $75 = $450.00
- TS-004: 2 × $75 = $150.00
- New segment: 1.5 × $75 = $112.50
- ADJ-001: −$150.00
- **Amount: $450 + $150 + $112.50 − $150 = $562.50**

### Step 4 — The review screen renders

The admin sees:

| WorkLog ID | Task | Amount |
|---|---|---|
| WL-001 | API Integration | $562.50 |
| WL-002 | Bug Fix Sprint | $562.50 |

`previewTotal` = $562.50 + $562.50 = **$1,125.00**

The Confirm button reads: **"Confirm Settlement: $1,125.00"**

### Step 5 — Settlement execution

The admin clicks Confirm. `runSettlementForUser("USR-001")` runs. The server has been restarted, so `settledWorkLogIds` is empty, nothing is skipped.

The backend independently fetches the same worklogs (`getOpenWorkLogsByUser`), the same segments (`getTimeSegments`), and the same adjustments (`getAdjustments`). It uses `calculateWorkLogAmount` from `calculations.ts`, which is mathematically equivalent to the inline calculation in the GET handler (both compute `sum(hours × rate) + sum(adjustments)`).

Same data, equivalent logic, same results: WL-001 = $562.50, WL-002 = $562.50. Remittance total = **$1,125.00**. Matches the preview.

### Step 6 — The ledger

| Remittance | Month | Amount | Status |
|---|---|---|---|
| REM-001 | January | $450.00 | COMPLETED |
| REM-002 | February | $1,125.00 | PENDING |

**Total paid to Alice:** $450 + $1,125 = **$1,575.00**

**What Alice should actually have been paid** (every segment counted once, every adjustment counted once):
- TS-001: 4 × $75 = $300.00
- TS-002: 3.5 × $75 = $262.50
- TS-003: 6 × $75 = $450.00
- TS-004: 2 × $75 = $150.00
- New segment: 1.5 × $75 = $112.50
- ADJ-001: −$150.00
- **Correct total: $1,125.00**

**Overpayment: $1,575.00 − $1,125.00 = $450.00**

The overpayment is exactly what Alice was paid in January. TS-003, TS-004, and ADJ-001 were all included in the February calculation even though they were already settled and paid out in REM-001.

### Step 7 — Why agreement is worse than disagreement

Here's the insidious part: the preview and the settlement **match**. Both say $1,125.00. The admin reviewed $1,125.00, confirmed $1,125.00, and the success screen shows $1,125.00. Everything looks correct.

If the numbers had disagreed, say the preview showed $1,125 but the backend settled $675, the admin would have noticed and investigated. A discrepancy is a signal that something changed, which prompts questions.

But because they agree, the admin has full confidence the settlement is correct. They lose the one signal that could have caught the bug: the feeling that "something doesn't add up." The system looks like it's working perfectly while silently overpaying $450. WL-002 is being re-settled with segments and adjustments that were already paid in January, and absolutely nothing in the system flags it.

---

## Q5: Fix Evaluation

### Fix A — `filterNewSegments`

### 1. Which segments survive the filter?

`worklog.lastSettledAt` = `"2025-01-31T18:00:00Z"`. `filterNewSegments` keeps segments where `createdAt > lastSettledAt`:

- TS-003 (created Jan 12): Jan 12 > Jan 31? No **discarded**
- TS-004 (created Jan 13): Jan 13 > Jan 31? No **discarded**
- New segment (created in Feb): Feb > Jan 31? Yes **kept**

Only the new segment survives. That part works correctly.

### 2. What does `calculateWorkLogAmount(newSegments, adjustments)` return?

Here's the problem: `adjustments` is **not filtered**. It still contains ADJ-001 (−$150, created Jan 30). That adjustment was already applied in the January settlement.

So the calculation becomes:
- Segments: 1.5 × $75 = $112.50
- Adjustments: −$150
- **Result: −$37.50**

Alice would be charged $37.50 in the February settlement. That's wrong, she already had the $150 penalty deducted in January. The correct amount for February is just the new segment: $112.50.

Fix A trades one bug for another. It correctly filters old segments but double-applies old adjustments. To make this approach work, adjustments would need the same filtering treatment, but `filterNewSegments` only handles segments, and there's no equivalent for adjustments.

### 3. Strict greater-than edge case

If a segment's `createdAt` is exactly equal to `lastSettledAt`, say both are `"2025-01-31T18:00:00Z"`, the filter excludes it because `>` is strict, not `>=`.

Scenario: A freelancer submits a segment at 18:00:00Z. The settlement runs at the same timestamp. If the segment was inserted after `getTimeSegments` ran but before `updateWorkLogStatus` set the timestamp, it wasn't included in the settlement calculation. Next time around, `filterNewSegments` excludes it because its `createdAt` equals `lastSettledAt`. The segment falls through the cracks, never paid.

With millisecond precision this is unlikely but not impossible, especially under load or if timestamps are truncated to seconds. The financial impact is the full value of the lost segment, silently unpaid forever. The freelancer would have to notice the discrepancy on their end and raise it manually.

### Fix B — Pre-Flight Validation

### 4. Does it prevent Q2's stale-data problem?

Yes, it does catch the Q2 scenario. The pre-flight re-fetch would pick up ADJ-004, compute a different `freshTotal`, and the `Math.abs(freshTotal - previewTotal) > 0.01` check would trigger the warning. The admin would see the updated numbers and have to re-review before proceeding. That's a real improvement over the current behavior.

### 5. Can data change between pre-flight and settlement?

Yes. Between the pre-flight `fetchWorklogs` (which is a `GET` to the API) and the backend's `runSettlementForUser` execution (triggered by the subsequent `POST`), data can absolutely change. Someone could add an adjustment, a segment, or another settlement could run.

This is a **Time-of-Check-Time-of-Use (TOCTOU)** race condition. The check (pre-flight fetch) and the use (backend settlement) are two separate, non-atomic operations with an unprotected gap between them.

Is the window small enough to ignore? No, not in a financial system. The window is the network round-trip time plus any server-side queuing, which could be milliseconds or seconds. In a payments context, even a rare race that causes incorrect payments is unacceptable. You need transactional guarantees, not just a probabilistic reduction in risk.

### 6. Do the GET handler and settlement compute the same amounts?

Looking closely, the GET handler in `api.ts` computes amounts inline:
```typescript
const amount =
  segments.reduce((sum, s) => sum + s.hours * s.ratePerHour, 0) +
  adjustments.reduce((sum, a) => sum + a.amount, 0);
```

While `settlement.ts` uses `calculateWorkLogAmount` from `calculations.ts`, which does:
```typescript
const segmentTotal = segments.reduce(
  (sum, segment) => sum + calculateSegmentAmount(segment), 0
);
const adjustmentTotal = adjustments.reduce(
  (sum, adjustment) => sum + adjustment.amount, 0
);
return segmentTotal + adjustmentTotal;
```

Mathematically, they're equivalent, both compute `sum(hours × rate) + sum(adjustments)`. They also call the same database functions (`getTimeSegments`, `getAdjustments`). So yes, for the same worklogs they produce the same numbers.

But this is fragile. The logic is duplicated across two files; the GET handler reimplements the calculation inline instead of calling `calculateWorkLogAmount`. If someone updates the calculation logic in `calculations.ts` (say, to apply tax withholding), the GET handler wouldn't pick up the change. The preview and settlement would silently diverge. This is a DRY violation waiting to cause problems.

### 7. The root cause

Both fixes are addressing symptoms. Fix A tries to filter what gets recalculated. Fix B tries to catch staleness before confirming. Neither addresses the real problem.

The fundamental flaw is that **the system doesn't track which segments and adjustments have already been paid**. The settlement treats a worklog as an atomic unit; it recalculates the full amount from all segments and adjustments every time. When a worklog is reopened (because a new segment was added), all of its previously-settled segments and adjustments get recounted. There's nothing in the data model that says "TS-003 was already paid in REM-001, don't count it again."

The fix requires a structural change across the stack:

**Data model:** Add a nullable `remittance_id` foreign key to both `time_segments` and `adjustments`. When a segment or adjustment is included in a settlement, stamp it with the remittance ID it was paid in. Unsettled items have `remittance_id = NULL`.

**Backend (settlement):** During settlement, only query segments and adjustments where `remittance_id IS NULL`, these are the items that haven't been paid yet. After creating the remittance, update each included segment and adjustment with the new remittance ID. All of this, the status update, remittance creation, line items, and segment/adjustment stamping, must happen in a single database transaction. If any step fails, everything rolls back.

**Frontend:** Send the specific worklog IDs and expected amounts in the confirm request. The backend validates these before executing, rejecting the request if the numbers don't match.

This guarantees no segment or adjustment is ever double-counted, regardless of timing, reopening, server restarts, or retries. The `remittance_id` stamp on each segment/adjustment is the durable, per-item record of what's been paid, which is the piece of information this system is fundamentally missing.
