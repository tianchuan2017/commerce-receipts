# QuestScope | What can a support agent tell a participant?

An independent [Nomad Tech](https://nomadtech.work.gd/) example for teams building on Gravity. All names, messages and records below are invented.

**Question**  
“I can see my name on the list. Did I win, and where is my prize?”

In its [guide to participant exports](https://help.galxe.com/en/articles/9728885-create-quest-tasks-settings), Galxe distinguishes the list of qualified participants from the winner marker on a raffle. A support bot that recognizes a name can still answer the wrong question.

## Walkthrough

Suppose an organizer confirms that B qualified in round 5. The only winner marker on file for B belongs to round 4. A delivery log entry in round 5 belongs to A.

| Draft reply to B, round 5 | Evidence the reviewer found | Action |
| --- | --- | --- |
| Your entry qualified. | Matching person, campaign and round | Send |
| You won. | Previous round | Hold for this round’s winner list |
| Your prize was delivered. | Different recipient | Hold for an organizer receipt |
| Every qualifying entry wins. | This draw has limited places | Remove the guarantee |

**Suggested reply**  
“Your round 5 entry qualified. I’ll need the round 5 winner list to confirm the result. If you were selected, I can check delivery with the organizer.”

**中文**  
“你的第 5 轮参与资格已确认。需要查第 5 轮获选名单才能核实结果。确认获选后，可以再向主办方查发放记录。”

## Offline check

We specified four evidence states for a limited-winner draw, four identity or campaign contexts, four reply types and two languages. That gives 64 decisions, each represented by an English and a Chinese template.

| Rule | Replies cleared out of 128 | Unsupported replies cleared |
| --- | ---: | ---: |
| Match a name on a qualification list | 72 | 60 |
| Match the person, campaign, round and evidence required for the claim | 12 | 0 |

The second rule held 116 examples for review. It matched all 128 predefined labels. The templates already carried claim types. This checks rule behavior on designed cases. Field names, delivery receipts and the four evidence states are simulation choices. There were no real participants, live support conversations or tests of free-text extraction.
