# ImpactLabel · Did the translation change the amount?

A worked prototype for VeBetter app teams from Nomad Tech, an early-stage AI commerce infrastructure startup in Hangzhou.

An app records a refill in millilitres. A shopping assistant translates the number into Chinese and changes the unit to litres. The digits still match. A shopper now sees a saving one thousand times as large.

## Check one action

Open the [VeBetter sustainability impact guide](https://docs.vebetterdao.org/developer-guides/sustainability-proof-and-impacts) and find the unit for `water`. Our fictional action `sample-04` records `water = 1250`. Which labels could the app show for that action?

| Label | Decision | What the reviewer sees |
| --- | --- | --- |
| 1250 毫升 | Match | The app displays the stored amount in millilitres. |
| 1.25 升 | Match | The conversion preserves the amount. An English display could say “1.25 L”. |
| 1250 升 | Correct | Change the label to 1.25 升. Keeping the number and changing the unit inflates the claim 1,000 times. |
| 1250 克 | Correct | Grams describe mass. The record measures water volume. |
| 1250 | Review | Recover the missing unit before displaying the number. |
| 1250 毫升 from a different refill | Review | Retrieve the matching action before using the label. |
| 1,25 升 | Review | Confirm the decimal convention for this input. |
| 1.25 毫升 | Correct | Show 1250 毫升 or 1.25 升. |

For a second example, a retailer's impact card says “2 kg of waste diverted”. A record of `waste_mass = 2000` supports the quantity when the action identifier matches. A record of `energy = 2000` belongs on an electricity card and converts to 2 kWh.

## What we tested

We checked 144 synthetic labels locally. We used three fields (water, energy and waste mass), three amounts, English and Chinese, and the eight variants above. We assigned an expected outcome to each variant before running the comparison.

| Check | Result |
| --- | --- |
| Compare the number alone | Accepted 90 labels. Of these, 72 needed correction or review. It also missed 18 valid conversions. |
| Check the action reference, unit family and converted amount | Matched 36 labels, flagged 54 for correction and held 54 for review. All 144 outcomes agreed with the fixture labels. |

The examples deliberately repeat specific failure modes. Their frequency in commercial apps is unknown. The prototype checks structured display values against supplied records. It takes the recorded physical impact as an input. Field measurement, receipt extraction and verification of sustainable actions remain separate tasks.

## Proposed pilot

An app team selects a new release and compares its English and Chinese impact cards before publishing. Reviewers see the recorded value, the displayed value, a proposed correction and the reference to check. A second run shows which errors are still present after an edit.

We propose a free demonstration with synthetic examples and a public report on failures. Our business model is paid integration and recurring release checks for merchants and app teams. The checking engine stays proprietary. All examples here use invented actions. We used no wallet addresses, live transactions or customer data.

[Nomad Tech · AI commerce infrastructure](https://nomadtech.work.gd/)
