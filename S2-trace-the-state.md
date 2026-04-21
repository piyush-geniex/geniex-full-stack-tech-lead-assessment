1. What total does the "Confirm" button still show?

Answer - The review tab still has the old worklogs from the last fetchWorklogs.
This is because nothing has called loadWorklogs again. So button still displays "Confirm Settlement — $50.00."


2. The admin clicks Confirm. ...
Answer - calculateWorkLogAmount will produce

WL-003 : segments 250 + adjustments (-500 + 300)
calculateWorkLogAmount = $50.00  


3 - Settlement Review screen
The success screen renders settlementResult.totalAmount, which is result.remittance.totalAmount from the POST response.
So the admin will see - 350.

They approved - $50 but the success screen will show $350 which is the executed payout

Yes, As discussed in the architecture solution DOC, it can be prevented by correctly building the settlement api
sending worklog IDs + expected amounts (or total + asOf/version) 

4. Financial harm
This is not a UX problem. It can definately cause financial harm, the business can overpay or underpay relative to what the reviewer believed they approved.


The actual business problem is approval, I mean the approver is aprroving 50 dollar, but 350 is going from the account, this can casue disputes, compliance and overall trust in the institution. 