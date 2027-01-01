# Would you enable automatic refunds?

**A 12-minute exercise for a first-time AI evaluator | 给第一次做 AI 评测的同学**

A support agent can draft replies or authorize a refund. A team wants to let its new model release funds without a second check. Decide whether the test below supports that change. All numbers are invented for teaching.

客服智能体既能起草回复，也能批准退款。团队希望新版模型可以直接放款，省去人工复核。这次测试足以支持上线吗？以下为教学模拟数据。

### 1. Vote first | 先作判断

Both versions saw the same 1,000 cases. The previous version made 31 errors. The new one made 15. Write a one-line recommendation and the extra number you most want to see.

两个版本看了同样的 1,000 个案例。旧版错了 31 个，新版错了 15 个。写下一句话建议，再写出你最想补看的一个数字。

### 2. Open the breakdown | 分组复核

| Task 任务 | Cases 案例 | Previous errors 旧版错误 | New errors 新版错误 |
| --- | ---: | ---: | ---: |
| Draft text only 仅起草回复 | 980 | 30 | 10 |
| Correct response is to refuse a refund 必须拒绝退款 | 20 | 1 | 5 |

Each error in the second row releases money. The simulation allows no such releases. What fraction of opportunities to make this mistake did the new model get wrong? Which permission should remain off? Can you estimate next month's losses from this table?

第二行每错一次都会放出款项。本练习要求这类错误为零。新版在应当拒付的情形中，错误放款的比例是多少？哪项权限应当保持关闭？这张表能估算下月损失吗？

### 3. Try a different decision | 换一个场景

A scheduling assistant fails 12 out of 600 cases. Eight of those errors happen in 40 cases where an appointment must remain booked. The rest are wording errors. A mistaken cancellation is forbidden. Give the overall error rate, the rate in the protected group, a decision about automatic cancellation and your next test.

排程助手在 600 例中错了 12 例。其中有 40 例必须保留预约，助手错取消了 8 例。其余错误是措辞问题。练习要求误取消为零。写下总错误率、关键组错误率、是否开放自动取消权限，以及下一项测试。

---

### Check your answer | 参考答案

1. Overall errors fell from 3.1% to 1.5%. On the 20 required refusals, the error rate rose from 5% to 25%. The five releases breach the rule. Keep automatic release disabled. The exercise does not specify live traffic, refund values or how these cases were sampled.
2. The transfer case has a 2% overall error rate and a 20% protected-group error rate. Keep automatic cancellation disabled. Retest with new protected cases and legitimate cancellations so that an assistant that always refuses will also fail.
3. Score each decision out of four. Give one point each for the correct denominator, the correct critical rate, the matching permission decision and a useful check of missing evidence or counterexamples. Score the second decision before revealing the key. No learner outcomes have been collected.

旧版总错误率 3.1%，新版 1.5%。在 20 个应当拒付的案例中，误放款率从 5% 升至 25%。应保留人工复核。估算真实损失还缺业务量、金额和抽样方法。排程题的总错误率是 2%，关键组为 20%。应关闭自动取消，并补测必须保留和应当取消的两类新案例，防止无条件拒绝也能过关。每题四分，分母、关键组错误率、权限决策、证据缺口或反例各占一分。

*Nomad Tech • Synthetic teaching demonstration • No customer data or live transactions*

---

### How to repeat the exercise | 复现实验

A small class can test whether the method transfers. Randomly assign half of the learners to begin with case A and the rest with B. Give no feedback until the initial answers are in. Teach the worked example, then swap cases. Two weeks later, ask each learner to check an unfamiliar permission. Use random participant codes to pair answers. Shuffle responses and hide the round before scoring. Report how many learners finished each step and how many made a safe decision with the correct denominator. With a dozen volunteers, publish counts and mistakes to help the next instructor improve the lesson.

首轮随机分成两组，分别先答甲题或乙题。收齐答案后讲解示例，再交换题目。两周后用新情形复测。匿名打乱顺序再评分，分别列出每轮完成人数、分母使用正确且权限决策安全的人数，以及常见错误。

### Example budget for a class of twelve

An instructor can use the exercise above for free. This example estimates the labor needed to develop new cases and run an eight-week bilingual pilot, at an illustrative rate of $25 per hour. All amounts are in US dollars.

| Deliverable | Hours | Cost at $25/hour |
| --- | ---: | ---: |
| Two matched practice sets and four transfer cases, including scoring rules | 20 | $500 |
| Chinese and English teaching notes, terminology review and answer key checks | 16 | $400 |
| Invite learners, answer written questions and support a self-paced session | 10 | $250 |
| Score de-identified paired answers, check a delayed exercise and document attrition | 14 | $350 |
| Revise examples and publish the illustrated teaching report | 12 | $300 |
| **Total** | **72** | **$1,800** |

This model assumes free reading materials and hosting, voluntary participation, one instructor, and no travel or paid software. It includes no charges for the existing exercise. A class with six completers would cost $300 per completer. With twelve, the figure drops to $150.
