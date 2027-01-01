# Which return period did the shopper see?

Imagine two identical books bought one day apart. The shop changes its terms at midnight on April 1. A chatbot reading the newest page tells both customers they have 30 days. On the older order, it has just promised 16 extra days.

**Policy Window** is a prototype for [Nomad Tech](https://nomadtech.work.gd/). Its job is to give a support agent the right edition of a policy to review. It never issues a refund.

| Order in shop North, market A | Records for that item | What the reviewer sees |
| --- | --- | --- |
| Book on March 31 | The previous edition ran through March 31. | 14 days · edition 1 |
| Book on April 1 | A new edition took effect that morning. | 30 days · edition 2 |
| Book on April 1 | Only market B has a new edition. | Check the market A publication. |
| Bag on April 2 | Two editions cover April 2, one says 7 and one says 10. | Show both sources to a reviewer. |

## Replay the test

Use two sellers, two markets and two item categories. The old period is 14 days in market A and 21 in B. On April 1 it changes to 30 days for books and 7 for bags. Use the day before, the day of and the day after the change. In this fixture the seller publishes dates in a single store calendar, with the start included and end excluded.

For each of the 24 purchases, try six sets of records. Start with the two correct editions. In three separate copies move the applicable one to a different seller, market or category. Then omit it. Finally add a conflicting one-day exception. The expected results are assigned from the purchase date and the test condition before either lookup runs.

| Result on 144 synthetic cases | Newest matching edition | Edition covering the order date, with a check for conflicts |
| --- | ---: | ---: |
| Correct period on 24 complete histories | 16 | 24 |
| Incorrect period on those histories | 8 | 0 |
| Cases referred for review among 120 deliberately incomplete or conflicting histories | 0 | 120 |

Both lookups filter seller, market and item. Five of six scenarios deliberately break the history. The counts show how the rules behave under these faults. They do not estimate how often a store makes mistakes.

## Proposed ChainBounty integration

A participating shop would use a sponsored publisher to record its **public** policy editions on ChainBounty mainnet. Each event would identify the publisher, market, item class, effective interval, edition and a public source. A reviewer could inspect the relevant event and the original wording side by side. Changing terms would add an edition so the previous one remains available.

The reader would check the publisher and the record available at purchase, flag late changes, and show the relevant wording only when the source agrees. Order details stay local. Regional consumer rights, timing exceptions and the final decision stay with the reviewer. The demonstration above uses a local fixture. Publisher enrollment, mainnet work and tests with merchants are future work.
