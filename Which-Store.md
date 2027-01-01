# Which store can issue my return label?

**Nomad Tech · AI commerce research · 1 January 2027**

Two assistants are called *Orbit Returns*. A buyer in Britain wants a return label for an R7-UK. The directory still lists both assistants as active. The merchant moved its UK support desk from one to the other at noon.

**The order of search results changed the first-active recommendation in 121 of 144 synthetic pairs.** Checking each desk against a dated merchant record kept the recommendation stable in all 144. The test used invented data and ran locally. It measures the behavior of three routing rules on deliberately difficult cases.

## One handover at noon

At 12:00 UTC on 1 January, a shopper asks where to start a return. A directory supplies two records in the same identity registry.

| Field | West desk | East desk |
| --- | --- | --- |
| Display name | Orbit Returns | Orbit Returns |
| Agent ID | 41 | 57 |
| Active | Yes | Yes |
| Web endpoint | `west.example/returns` | `east.example/returns` |
| Merchant lists the desk for | GB · R7-UK · return label | GB · R7-UK · return label |
| Valid from, UTC | 1 Dec, 00:00 | 1 Jan, 12:00 |
| Valid until, UTC | 1 Jan, 12:00 | 31 Jan, 00:00 |
| Decision at noon | Expired | Recommend East |

> **Reply to the shopper**  
> Use the East desk for the R7-UK. The merchant switched UK label requests there at 12:00 UTC. Your return still needs approval.

The prototype names a desk. It sends no order details, requests no label and makes no payment.

## What the directory and merchant each supply

The [ERC-8004 identity registry and registration file](https://eips.ethereum.org/EIPS/eip-8004) give applications a way to look up an agent and its services. The [BNB Agent SDK](https://docs.bnbchain.org/developer-kit/bnbagent-sdk/) is the target for a read-only follow-up. A deployment would resolve the agent from a trusted registry and check the service domain. This exercise assumes the directory entries and merchant source have already been authenticated.

The following example is **a proposed merchant record**. Its scope, status and time fields belong to this experiment. The registry address is a dummy value with BNB Smart Chain's chain ID.

```json
{
  "agentRegistry": "eip155:56:0x1111111111111111111111111111111111111111",
  "agentId": 57,
  "endpoint": "https://east.example/returns",
  "purpose": "return-label",
  "market": "GB",
  "variant": "R7-UK",
  "status": "listed",
  "from": "2027-01-01T12:00:00Z",
  "until": "2027-01-31T00:00:00Z"
}
```

A desk qualifies when it is active, the registry and ID match, its web endpoint agrees with the merchant record and the record covers the exact request. The start instant counts. The end instant falls outside the window. If exactly one desk qualifies, show it with the reason. If neither qualifies, ask the merchant to check. If both qualify, ask which desk to use.

## How to reproduce the comparison

Assign each desk one of 12 states. Start with a current, correctly listed record for the requested task. For each of the following states, change only the indicated field.

| Class | States |
| --- | --- |
| Qualifies | Current throughout, starts exactly now |
| Time | Expires exactly now, starts one second later |
| Request | Different market, different variant |
| Directory | Inactive desk, merchant names a different ID, merchant names a different registry, merchant has an old URL |
| Listing | Withdrawn, missing |

Pair every West state with every East state and show each pair in both orders. The expected answer comes from the two state labels. Across 144 pairs, 40 have one matching desk, 100 have none and four have two. For each of the 288 presentations, count where the rule sends the shopper or whether it asks for review.

| Rule | Correct desk | Correct review | Missed sole match | Out of scope | Chose between two matches |
| --- | ---: | ---: | ---: | ---: | ---: |
| First active desk | 44 | 2 | 0 | 234 | 8 |
| Choose only if one desk is active | 8 | 172 | 72 | 36 | 0 |
| Check the merchant record | 80 | 208 | 0 | 0 | 0 |

The second rule also stayed consistent when the list was reversed. It missed 72 of the 80 opportunities to give a direct answer. **Record the missed answers alongside the wrong referrals.** A system can look consistent by asking almost everyone to wait.

## What remains to test

These cases weight every state equally, including missing and expired records. A store with few departures from its directory could see very different rates. The experiment omits conflicting revisions, unexpected redirects, stale caches and changes of ownership. A follow-up would replay those cases with the SDK and ask support staff to review the handovers in English and Chinese. The measures would be wrong referrals, avoidable escalations and review time.

[Nomad Tech](https://nomadtech.work.gd/) is an early-stage AI commerce infrastructure project in Hangzhou. This research note and its synthetic example are public. The commercial implementation and merchant data stay private.
