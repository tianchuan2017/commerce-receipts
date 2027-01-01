# PassRelay

A player bought a season pass for a game. The first network recorded a request to issue the pass on another network. The player wants to know whether the pass is available.

## How the support answer changes

This is a synthetic case for order G-17. M-08 is a short display label for a message identifier. The four snapshots illustrate the questions the support desk asks before it answers.

| Time | What the reviewer can see | Answer |
| --- | --- | --- |
| 14:01 | The source gateway recorded GmpCreated for M-08. | Your request is in progress. |
| 14:03 | A destination event references M-09. | We are checking which message belongs to this order. |
| 14:04 | M-08 has a successful GmpExecuted result on the expected route and the explorer reports COMPLETED. | The request went through. We are checking the pass with the issuer. |
| 14:05 | The issuer links an active pass to G-17 and M-08. | Your season pass is ready. |

A failed execution sends the case back to support. A revoked or missing entitlement requires an issuer check even when the transport succeeded. The tool will never submit a message, retry an order or issue a pass.

## Local audit

I made a structured test grid with two values each for source presence, message ID match and route match. I then varied the final outcome (complete, failed or pending), execution result (success, revert or pending) and pass status (issued, unknown or revoked). Each of the 216 combinations appears once, including conflicting snapshots.

| First applicable outcome | Cases |
| --- | ---: |
| Source evidence missing | 108 |
| Message ID mismatch | 54 |
| Route mismatch | 27 |
| Delivery failed | 15 |
| Delivery pending | 9 |
| Check with issuer | 2 |
| Pass issued | 1 |

A rule based on the source event alone reports 108 passes ready, including 107 false positives. The full local check reports one pass ready. These are synthetic stress cases. The next test will use public Analog records paired with synthetic merchant orders and bilingual support questions.

## Proposed read-only interface

A case includes an order alias, expected source and destination, message ID, gateway events, final outcome, entitlement and observation time. It returns a status, the first missing or conflicting record, a proposed reply and links for the reviewer. Network data comes from the [Analog message lifecycle](https://docs.analog.one/documentation/developers/analog-gmp/developers-guide/track-gmp-messages). The merchant supplies the order and entitlement link. The application keeps private order data off-chain.

Chuan Tian · [Nomad Tech](https://nomadtech.work.gd/) · 1 January 2027
