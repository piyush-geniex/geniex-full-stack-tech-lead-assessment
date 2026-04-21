1. Question Which Segments ...

lastSettledAt = "2025-01-31T18:00:00Z"  
My Rule: createdAt > lastSettledAt
So only the new 1.5h segment - will be used

2. There is still payment mistake
newSegments total: 1.5 × 75 = 112.50
Adjustments still all rows: ADJ-001 = −150
calculateWorkLogAmount(newSegments, adjustments) = 112.50 + (−150) = −37.50

3. It can happen, but the likelihood is low




Frontend Questions

4. Yes — the pre-flight fetch sees the new adjustment before POST 

5. Yes — another write to db can happen in between. I am not sue if there is any term for this.
In financial system, where money is invovlved, no gap is small


6. Both of these calculates similiar numbers using same formula, but its redundant. It should use the same common function


7. The problem with the app is that it doesnt track which hours and which adjustmenrts were already paid,

In a real app we should track payment against each time entry and each adjustment.

Settlement should only pay what’s still unpaid, in one database transaction.
the confirm step should send exactly what the admin is approving