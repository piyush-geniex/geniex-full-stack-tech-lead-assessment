# Q1

## 1 Three Concrete Scenarios

1. A scenario could be when the `POST` request if made and the `useEffect` polls shortly after the request has been made. Some Workglos could have been marked as settled and those would not be displayed in the `SettlementReview` view.

2. Another Scenario could be when a worklog is added while for the user while another admin is currently reviewing the user's `worklogs`. Settlement action can be carried out before the polling takes place and a result returned that didn't match the initial data displayed in the `SettlementReview` view.

3. If multiple settlements are run on the same worklog at the same time or close to the same time, the backend would skip already settled `worklogs` and would return a lower amount reviewed by the admin

## 2 UX Issues and wrong state indication

There are no indications in the UI that the amount displayed by `settlementResult` is different from the `previewTotal` because the `table`, the `preview total` and the `confirm button` are hidden but the `settlementResult` view. If the admin is paying attention to the amounts, it can cause confusion as to seeing a different amount from what was expected.

## 3

The issues that can be cause with no worklog IDs, no amounts, no idempotency key is an idempotency issue where full or partial settlements can be run worklogs that have already been settled instead of running only once. Some worklogs could be settled while others still awaiting settlement and this can cause the wrong `settlementResult` to be displayed to the admin becayse some of the `workLogIds` will exist in the `settledWorkLogIds` Set by the time the second request is coming in.

<!-- The `settledWorkLogIds` Set can help in preventing double payments when -->

## 4

Part of the solution to creeating a robust settlement contract would be to make the settlement process a transaction so if there is a failure or discrepancy in any part of the operation, it can be rolled back and an error response be sent back to the admin.

### Frontend sends

1. An `idempotencyKey` (UUID) generated when the admin is viewing the user's worklogs.
2. The expected total amount
3. The worklog IDs being settled

### Backend validates

1. Validated the `idempotencyKey` hasn't been used and then can it continue with the settlement operation
2. Check that the `totalAmount` matches the amount sent from the frontend
3. All worklogs sent from the frontend exist and are `OPEN`

### Retries

They should handled using the `idempotencyKey`, if the key exists, return the result of the opration.

---

# Q2

## 1

The `SettlementReview` component will still have the amount gotten from the initial poll which is **$250 for WL-003, $300 for WL-004 and -$500 for ADJ-002 on WL-003** the confirmation button will show **"Confirm Settlement — $50.00"**

## 2

`calculateWorkLogAmount` will produce **$350**, _$250 (WL-003) + $300 (WL-004) - $500 (ADJ-002) + $300 (ADJ-004)_

## 3

The success screen displays **$350**. The discrepancy could have been caught in the frontend if there was a refresh before confirmation, the frontend sending the expected amount and the backend valdiating that amount.

## 4

It is not purely a UX problem. Issues can arise if the fraudulent modifications are made just before the admin confirms the amount and end up in settling the wrong amount for the user been reviewed.

---

# Q3

## 1

**WL-003** and **WL-004** are settled in the DB but Bob would not have been paid any amount because no Remittance would have been created for Bob

## 2

The UI still shoes the previous worklogs that belong to Bob, the error message is displayed on the screen and the confirmation button clickable.

## 3

The request goes through but `db.getOpenWorkLogsByUser("USR-002")` returns no open worklogs for Bob. `runSettlementForUser` returns null because there are no open worklogs.
The frontend will receive a `200` status with the response `{ message: "No open worklogs found for this user." }`

## 4

`result.remittance` will be undefined and trying to access `id` or `totalAmount` will throw an error `cannot call totalAmount of undefined`. The admin will see the same screen with the error `Settlement failed. Please try again.`

## 5

Database - **WL-003 and WL-004** are settled, no remittances created
In-memory - `settledWorkLogIds` will have **WL-003 and WL-004**
Frontend - The admin sees a list of worklogs and an error message, most likely `Settlement failed. Please try again.`
New admin - the admin sees the message `No open worklogs to settle.`
Settlement - No, Bob's worklogs cannot be settles through normal operations, **WL-003 and WL-004** would have to be marked as `OPEN` before they can be settled again.

---

# Q4

## 1

**WL-002** status is now `OPEN`.

## 2

**WL-001 and WL-002** are returned

## 3

**WL-001** - has **TS-001** -> (4 _ 75 = 300) & **TS-002** -> (3.5 _ 75 = 262.5), 300 + 262.5 = 562.5 (no adjustments)
**WL-002** - had **TS-003** -> (6 _ 75 = 450), **TS-004** -> (2 _ 75 = 150) & **new (TS-010 possibly)** -> (1.5 \* 75 = 112.5), 450 + 150 + 112.5 - 150 (**ADJ-002**) = 562.5

## 4

The admin seeing **WL-001**: $562.50, **WL-002**: $562.50, preview total - $1125.00
button `Confirm Settlement — $1125.00`

## 5

Yes it computes the same amount as in step 3, `$1125.00`

## 6

- **REM-002** - $1125.00
- **Total Paid** - $1575.00
- **Correct total** - should be $1125.00
- **Overpayment** - $1575 - $1125 = $450

## 7

The issue here is the total amount to be paid out is wrong and because both the backend and frontend match, there would be no indication that anything is wrong and there is an overpayment

---

# Q5

## Fix A

1. **TS-003 and TS-004** are discarded and the new segment kept
2. 112.5 + (-150) = -37, no Alics is not paid the correct amount. The adjustment has already been applied and should not be re-applied.
3. If a segment is created while another settlement is happening or just before, that segment would be excluded from future remittances. It would mean the user is underpaid.

## Fix B

4. It fixes the stale data problem
5. The data can change between between the pre-flight `fetchWorklogs` and the `runSettlementForUser` execution. The window is not small enough to be ignored in a financial system.
6. They are not guaranteed to to return the same amount because of `settledWorkLogIds`, some worklogs could still exist in `settledWorkLogIds` Set.

7. The system tries to infer what the amount to pay is from the past settlements and adjustments instead of the exact amount that it needs and this can lead to double payments, missed history and wrong amounts.
   Good fixes for this would

- Use of transactions in the database
- Sending the exact items wanted for settlement
- Removing in memory `settledWorkLogIds` Set, (useless if the server is restarted, can't be shared across multiple instances, and cannot be cleared easily if there is an error along the settlement process)
- Work on the segments and adjustment level, instead of on the worklog level. It becomes easy to settle the wrong segments when you're selecting all segments from a worklog
