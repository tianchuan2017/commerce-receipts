# QuoteLens · What does the number on a quote card include?

A worked example from [Nomad Tech](https://nomadtech.work.gd/) for teams building customer-facing interfaces with the Uniswap Trading API.

## Try the display check

An assistant writes “After the app fee, the recipient would get **100 OUT**.” Its source shows an exact-input quote with 100 OUT as the quoted output. The app fee is 50 basis points, shown separately as 0.50 OUT.

**Suggested display** · Estimated output after the app fee **99.50 OUT**. Show the original 100 OUT and the 0.50 OUT fee in the breakdown.

| Example screen | Evidence in the test quote | Review |
| --- | --- | --- |
| Estimated output before the app fee is 100 OUT | Exact input, quoted output 100 OUT | Keep |
| Estimated output after the app fee is 100 OUT | Exact input, 100 OUT quoted, 0.50 OUT app fee | Correct to 99.50 OUT |
| Total input including the app fee is 12.50 IN | Exact output, 12 IN quoted, app fee expressed in OUT | Ask for a fee-inclusive input figure. Adding quantities in different units gives an unsupported result. |
| Estimated output after the app fee is 99.50 OUT | Exact input, 100 OUT quoted, fee rate present, amount missing | Request the missing fee field before showing a net amount |

The [quote reference](https://developers.uniswap.org/docs/api-reference/aggregator_quote) describes how the optional integrator fee affects each quote direction. Here IN and OUT are fictional units. The examples isolate this fee. Network fees, execution prices, slippage and settlement are outside the check.

## Small regression test

I wrote ten synthetic quote scenarios, each with two output precisions (6 and 18 decimals) and three possible display claims. Each scenario has a review key. The local prototype reads structured claims and normalized CLASSIC fields. It treats a partial fee record as incomplete for an after-fee claim.

A simple number comparison accepted 40 of the 60 examples. Of those, **16** needed a change or more information. The same comparison missed **four** supported displays because the value had already been adjusted.

| Prototype result | Cases |
| --- | ---: |
| Keep display | 28 |
| Correct amount | 8 |
| Check a missing fee field | 16 |
| Obtain the input total | 8 |

These are deliberately constructed test cases for a developer to reproduce. They measure behavior on this set only. No wallets, user records, live orders or paid API calls were involved.

Chuan Tian · Nomad Tech · Independent product demonstration · January 2027
