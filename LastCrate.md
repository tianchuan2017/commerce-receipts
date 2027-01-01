# LastCrate | Which surplus trays can a shop promise?

Nomad Tech · AI commerce infrastructure · Prototype research note

A grocer has four trays of ripe peaches and one is reserved. A directory lists individual trays and a second channel lists pairs. A buyer asks for five trays by 16:00. Is there enough fruit? The answer hinges on the lot number behind the two listings.

| What the shop confirms | What a shopping assistant can say |
|---|---|
| Both listings draw on the same lot | Only three trays are free. Ask whether three will do. |
| The pair comes from a separate lot with two available | Five are available at 16:00. Take three singles and one pair. |
| That second lot closes at 16:00 and pickup moves to 17:00 | Three trays remain available at the later time. |
| The reservation count is missing and the buyer wants three from the same lot | Ask the shop for the free quantity before offering three. |
| That count is missing but the buyer wants two, and a separate pair is confirmed | Offer the confirmed pair before its cutoff. |

## How the check works

Match listings to the shop's physical lot. Subtract reservations once. Reject closed pickup windows. Respect pack sizes and test the exact requested quantity. Ask one narrow question if the answer depends on a missing count. Leave the final reservation to the shop.

## Controlled test

The test varies shared versus independent lots, two to five trays in the first lot, zero or one reserved, requests for one to six trays, pickup at 16:00, 17:00 or 18:00, and visible or hidden reservations. The single-tray listing closes at 17:00. The pair listing closes at 16:00. Each closing time is inclusive. A distinct second lot has two free trays.

An independent reference enumerated every allowed combination of packs, including every possible free quantity when the reservation count was hidden. The prototype matched all 576 synthetic cases.

| Outcome | Cases |
|---|---:|
| Offer the exact quantity | 119 |
| Decline the requested quantity or time | 339 |
| Ask for the missing count | 118 |

Among 288 cases with known reservations, adding advertised quantities across active listings would have overpromised in 29. In 7 of those cases there were zero reservations, so the duplicate listing alone caused the error. A separate pair made 15 known-stock orders feasible that the first lot could not fill on its own.

## What to measure in a shop

Test in shadow mode before offering inventory to shoppers. Compare matched trading days by produce type and opening surplus. Record starting weight, confirmed pickups, cancellations, donations and end-of-day discarded weight. Report discarded kilograms per kilogram of opening surplus and the rate of broken pickup promises. Count an actual pickup once and keep donations separate from sales. A simulation measures recommendation errors. Waste reduction and climate effects still require field data.

All orders and inventory are invented for testing. No customer, merchant or partner relationship is implied. The commercial implementation stays private.
