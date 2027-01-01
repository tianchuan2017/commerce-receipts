# Which cart handoff should a person check first?

**DockReview · Nomad Tech · 1 January 2027**

A cart can finish its route while the wrong tote reaches the receiving bay. At the end of a shift, the receiving lead has time to check ten of a hundred visits first. How many real discrepancies in that simulated shift rise into the first ten?

This is a software experiment within Nomad Tech, a startup project building AI commerce infrastructure. It uses synthetic warehouse events. The prototype ranks a review queue. Only a person can resolve the record. There is no connection to a robot, camera, warehouse system, billing system or real order.

## Two tickets from the same shift

| Review order on day 101 | What the lead sees | What the simulation later reveals | A useful check |
| --- | --- | --- | --- |
| 1 · D101-071 | The receiver scan is missing. The bay differs from the plan, a cart scan repeated and two carts occupied the bay. | The wrong tote arrived. | Ask the receiver to compare the tote against the original pick list. |
| 2 · D101-006 | A different tote ID, a repeated cart scan, two carts at the bay and a late task event. | The receiver got the right tote. | Compare the time stamps and both labels before requesting a replacement. |

On this day, four of the ten records at the top of the queue contained handoff problems. The second ticket shows why the score should never trigger a refund, a second shipment or a finding against a worker.

## Test design

Each day contains 100 visits. The generator first chooses the eventual outcome of each visit, then samples observations that may be incomplete or misleading. A later audit supplies the outcome for scoring. The input is limited to seven indicators from the first five minutes after arrival. They cover a missing receiver scan, a tote ID mismatch, a bay mismatch, a repeated cart scan, a radio interruption, two carts sharing a bay and a late task event. Worker identity and the later outcome are excluded.

A regularized logistic regression learned from 6,000 visits on synthetic days 1–60. Of these, 471 involved an incident. Every method gets the same ten reviews per day. The fixed rule gives two points each for a tote or bay mismatch and one each for an absent receiver scan, repeated cart scan or late task event. Higher scores come first. Ties keep arrival order.

| Independent test | Incidents in 3,000 visits | Arrival order | Fixed rule | Learned ranking | Incidents outside the first ten per day |
| --- | ---: | ---: | ---: | ---: | ---: |
| Days 101–130 | 212 | 22 | 104 | 113 | 99 |
| Days 201–230 | 283 | 25 | 122 | 134 | 149 |

The three middle columns count incidents among the first 300 reviews in each test. The last column uses the learned ranking. In the first test, the learned queue surfaced nine more incidents than the rule. It did better on 10 days, tied on 18 and did worse on 2. Of 300 reviews, 187 involved correct deliveries. In the second test, the generator increased radio interruption probability from 7% to 23% and incident probability from 7% to 9%. The model and review budget stayed fixed.

Both tests use variations of the same generator. These results depend on its assumptions. We have no warehouse observations, site partner or measured labor savings. Open handoffs stay on the list, whatever their rank.

## A pilot a receiving lead can judge

We seek a warehouse operator or mobile robot integrator willing to evaluate historical, de-identified handoff records. The proposed pilot compares each site's existing review order with a ranking fixed before the holdout period. Supervisors would review corrections and time spent. They could reject the queue if it misses serious cases or takes longer. The pilot would run separately from live operations.

[Nomad Tech](https://nomadtech.work.gd/) builds tools for checking commercial claims against their sources. Its first public [100 research examples](https://nomadtech.work.gd/cases/) cover product recommendations. DockReview extends the question to the other end of a purchase. What supports the claim that the ordered item reached the intended receiver?
