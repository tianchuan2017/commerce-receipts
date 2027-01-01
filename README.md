# Did my purchase go through?

[Nomad Tech](https://nomadtech.work.gd/) builds AI tools that let a support team check an answer against the records behind it. These two worked examples cover separate questions a player can ask. All orders and events are synthetic. The prototypes run locally. The proposed network integrations are still to come.

## TillCheck

[Read the five-page proposal](TillCheck.pdf)

A game store quotes 24.900000 HLUSD for order C-42. A receipt can display 24.90 and still be short. A second receipt can match to the last digit and belong to another order. The support agent has to know which situation it is looking at.

| Order | Amount shown | Exact value at the invoice precision | Evidence | Answer to the reviewer |
| --- | ---: | ---: | --- | --- |
| C-42 | 24.90 | 24.900000 | Final receipt, fresh claim, linked to this checkout | Payment matches C-42. |
| C-42 | 24.90 | 24.899999 | Final receipt, fresh claim, linked to this checkout | Check the shortfall. |
| C-42 | 24.90 | 24.900000 | Prior claim on C-39 | Look up the earlier order. |
| C-42 | 24.90 | 24.900000 | Finality pending | Wait for a final receipt. |

A test grid varies the network (2), recipient (2), receipt state (3), finality (2), checkout link (2), prior use (2), time (2) and amount (3). These give 576 combinations. Exactly one meets all eight requirements. A comparison using only the recipient, success status and rounded amount accepts 96 rows. The full check accepts one. This stress test includes deliberately conflicting combinations. Each row has equal weight.

The invoice example uses six decimal places. The planned HeLa adapter will compare native values with integer arithmetic and keep [testnet and mainnet](https://docs.helalabs.com/network-endpoints-and-explorer/network-endpoints-and-explorer) separate. The reviewer retains control of the order.

## PassRelay

[Follow a game pass across two networks](PassRelay.md)

A support agent needs both the destination outcome of an Analog message and the issuer's record tying a valid pass to the order.

Chuan Tian · Nomad Tech · 1 January 2027
