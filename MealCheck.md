# MealCheck

**A receiving desk exercise for a rural preschool kitchen**  
Nomad Tech, Hangzhou. 1 January 2027.

A buyer expects 60 kg of potatoes by 06:00. Two deliveries arrive. Someone forwards a copy of the second slip. Does the kitchen have the full order on record?

| Time | Receipt | What the file says | Quantity counted |
| --- | --- | --- | ---: |
| 05:35 | A17, v1 | 3 crates at 10 kg each | 30 kg |
| 05:55 | B28, v1 | 2 crates at 10 kg each | 20 kg |
| 05:55 | B28, v1 | Copy of the same slip | 0 kg |

A sum of all rows gives 70 kg. The two distinct receipts account for 50 kg. The buyer has a specific question for the receiving team before service. **Was there a separate delivery for the missing 10 kg?**

If two copies of the same revision disagree, a human must reconcile them. If a corrected slip arrives at 06:01, it belongs in a later review. The buyer can still reproduce the 06:00 decision. This check concerns quantities on the slips. Only the receiving team can confirm what arrived.

## A fixed set of synthetic tests

We defined twelve situations before running the check. Each situation uses three fictional sites, three order lines (40 kg of carrots, 60 kg of potatoes or 80 kg of rice) and two cutoffs, for 216 cases. The expected decision and quantity were specified alongside each situation. We ran each case in its original order, in reverse order and in a seeded shuffle. The table counts each case once.

| Expected decision | Situations | Cases | Matching results |
| --- | --- | ---: | ---: |
| Covered | Exact quantity, arrival at the cutoff | 36 | 36 |
| Short | Partial delivery, copy, amendment, other site, other item, late correction, withdrawal, other order | 144 | 144 |
| Review | Conflicting entries, missing crate weight | 36 | 36 |

For comparison, a second calculation sums all rows with a known weight for the same kitchen, order and item up to the cutoff. It marks 72 cases as covered where a person should check a discrepancy. Copies, amended quantities, conflicting revisions and withdrawals each account for 18. The revision check avoided all 72 in these constructed examples.

The exercise tests rules on designed cases. The frequency of these events in working kitchens remains an open question. No school, buyer or supplier has contributed operational records. No child records are needed.

## Next test

Ask staff at three interested kitchens to compare the check against routine intake using de-identified records. Count missed discrepancies, extra alerts and minutes spent per order. Keep staff in charge of every operational decision. Stop if a known shortage is marked covered. Report findings in aggregate, including failures.
