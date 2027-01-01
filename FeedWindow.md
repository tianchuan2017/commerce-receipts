# When should a product card hide a converted price?

**FeedWindow · Nomad Tech, January 2027**  
A reproducible display test anchored to a single Flare Coston2 testnet block.

A shopper sees 1,611.276 USD in an assistant answer. An amount alone hides three useful facts. Which pair provided it? What was its decimal scale? How old was it when the answer appeared? The proposed display attaches those facts and shows a refresh message when one fails.

## A real, read-only observation

On 1 January 2027 at 10:25:32 UTC we read the Flare test network using the [official offchain guide](https://dev.flare.network/ftso/guides/read-feeds-offchain). We pinned a second read to block **39,784,884**. The block time and returned update time both read 1798799132. The values serve as test inputs only.

| Feed | Integer returned | Decimal places | Normalized value |
|---|---:|---:|---:|
| FLR/USD | 367071 | 8 | 0.00367071 |
| BTC/USD | 4941644 | 2 | 49416.44 |
| ETH/USD | 1611276 | 3 | 1611.276 |

The call used Coston2 chain ID 114, method eth_call and the FtsoV2 getFeedsById method at 0xC4e9c78EA53db782E28f28Fdf80BaF59336B304d. We used the three feed IDs in the order above, as in the official example. Block hash 0x6489a38535270f6a623ae0ffca34d1adb235167e8b60e28624a8d91eeddfc7fb. Historical replay depends on access to that block. The observation required no wallet or transaction.

## Ninety display cases

For every feed, vary the apparent age in seconds (−1, 0, 10, 11, 90), the decimal count (reported, one fewer, one more) and the currency label (USD or EUR). Score each card once, stopping at its first failure. A ten-second inclusive limit is an illustrative product setting we chose for this test.

| First check | Cases | Suggested response |
|---|---:|---|
| Update time lies in the future | 18 | Check the clock |
| More than ten seconds old | 36 | Refresh before displaying |
| Wrong currency label | 18 | Restore the source pair |
| Wrong scale | 12 | Recompute from integer and decimals |
| All checks pass | 6 | Show value with pair and time |

For example, a correct ETH/USD card can show 1,611.276 at 10:25:42 UTC in this replay. One second later it should switch to “Refreshing price”. Replacing USD with EUR makes it fail immediately.

**Scope.** These are manufactured card variations around a single observation. The counts describe the test design. A field study would need actual display errors, longer sampling and independent measurements of user comprehension.
