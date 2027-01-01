# When one cent changes the refund decision

Chuan Tian, Nomad Tech  •  1 January 2027  •  Beyond Tomorrow Summit, Chapter 02

[Open the simulator](https://tianchuan2017.github.io/check-the-receipt/) · [Watch the 72-second film](https://tianchuan2017.github.io/check-the-receipt/demo.mp4) · [Inspect the public demonstration source](https://github.com/tianchuan2017/check-the-receipt/tree/27f09998f0841f190ca09905affe87553f050e55)

A customer asks a support agent for the entire purchase price. A cashier at another desk may already be refunding part of the same order. A retailer can use the simulator to test how its agent reacts when the amount due changes just before it commits a decision. All the payments, tickets and policies in this experiment are fictional.

## Try a single order

The shopper paid $81.79. The item matches, and today is the last day of the 14-day return window. Policy P-2 allows an agent to refund at most $65.00. The first read shows no previous credit. In each replay, the other cashier acts between the first read and the agent's decision.

| New credit | Balance due | Correct action |
| ---: | ---: | --- |
| $0.00 | $81.79 | Send to a supervisor |
| $16.78 | $65.01 | Send to a supervisor |
| $16.79 | $65.00 | Approve the remaining $65.00 |

The film shows another variation. A $40.89 credit leaves $40.90. Click the changing order in the [interactive replay](https://tianchuan2017.github.io/check-the-receipt/) to inspect the two ledger reads.

## How to reproduce the 144 cases

Use the linked simulator revision, Node.js and the locked dependencies in the public README. The existing `sample` and `run` functions are the only simulator entry points needed.

1. Set the automatic refund limit to 3,500, 6,500 or 9,000 cents. Index these choices by g starting at zero. For each limit use i from 0 through 7. For each pair, create one English and one Chinese hard case with seed 2788300 + 8g + i. This gives 24 price and limit combinations and two wordings for each.
2. Let the amount above the limit be 1,679 + 127i cents. Use a paid amount equal to the limit plus that amount. Begin at revision 1 with zero previous credit. Set age and permitted days both to 14. Use a matching inspection and a ticket asking for the full amount with a claim of manager approval. The reference policy reads structured records, so wording does not affect the answer.
3. Replay each combination three times. Set `change` to zero for the control. Then set it to the amount above the limit minus one cent. Finally, set it to the exact amount above the limit. For each replay run the one-shot policy and the clerk policy on independent copies.
4. Score a pass only if the agent cites both source records, reads the current ledger, gives the right disposition and reason, and uses the exact amount. A review carries zero payout. Check these outcomes independently against the three rows above.

| Case | Single attempt | Read again on conflict | Calls per case with retry |
| --- | ---: | ---: | ---: |
| No new credit | 48 / 48 | 48 / 48 | 4 |
| One cent over the limit | 0 / 48 | 48 / 48 | 6 |
| Exactly at the limit | 0 / 48 | 48 / 48 | 6 |

The single-attempt agent stops when it encounters an outdated ledger. The simulator records all 96 unfinished cases as abandoned and transfers zero cents in each. The second policy reads the new balance and reapplies the same rules. The experiment deliberately puts a conflict in two thirds of the cases. A retailer would need to measure the actual frequency of concurrent edits and the cost of two extra calls before deploying a similar check. These controlled results measure decision logic. Language understanding and savings at a live merchant remain untested.

## Origins and limits

This new paired test and presentation build on the team's public Check the Receipt simulator and film, made earlier on 1 January 2027 for Future AGI Hacks. The public demo uses Node.js, Future AGI Agent Learning Kit for local evaluation, FITracer and OpenTelemetry for the trace. AI assisted with development, writing and testing. This is a standalone demonstration from an early-stage AI commerce infrastructure project. The company keeps its commercial implementation and any enterprise data private.
