# TableTalk | Did the fan actually climb the leaderboard?

A [Nomad Tech](https://nomadtech.work.gd/) demonstration for sports community managers. All snapshots and fan IDs are fictional.

The [Olympia guide](https://blockchain-sports.gitbook.io/atleta-network/guides/testnet-how-tos/use-atleta-olympia-leaderboard) describes a participant list with current positions and a separate referrals view. An AI assistant drafting a matchday update needs to know which numbers can be compared.

## One sentence, three reviews

**Draft**  
“You climbed to fourth.” / “你升至第四名。”

| Previous observation | Current observation | Review outcome |
| --- | --- | --- |
| B ranked ninth in this season | B is fourth | Keep the sentence |
| B ranked second in this season | B is fourth | Change to “You dropped to fourth.” |
| B had nine referrals | B is fourth | Say “You are fourth.” Ask for a previous position before describing movement. |

For the last row the number nine is valid, but it counts people. A reviewer needs the measurement type, member, time and competition scope beside each number.

## A reproducible paper test

Create eight pairs of observations. In the first three, rank rises, stays level or falls. For the other five, omit the prior value, substitute a referral count, switch the member, change the season or supply an observation from the future. For each pair try the three direction claims in English and Chinese, then reverse the source order.

| Result of checking 96 variants | Count |
| --- | ---: |
| Supported movement | 12 |
| Direction contradicted | 24 |
| Need a comparable snapshot | 60 |

A numeric comparison cleared 28 variants including 16 that lacked a comparable prior rank. The scoped rule matched all assigned outcomes and retained the same answer after reordering. Each language and order repeats a structured comparison. The test covers 24 distinct snapshot and direction combinations.

The cases use annotated templates. Season IDs and times are synthetic controls. This exercise measures the checking rule in isolation, with no live account data or model calls. A later operator trial would measure edits, review time and how often the original draft lacked a source.
