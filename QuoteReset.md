# The same amount can belong to a different quote

**QuoteReset · Nomad Tech, January 2027**  
A synthetic replay study for teams adding natural-language explanations to Omniston quote cards.

An app displays 24,506,000 output units and starts drafting an explanation. The stream reconnects. A new quote arrives with exactly the same output units. The old explanation finishes last. A check on the amount alone would let the card show reasoning for a superseded quote.

## One replay you can follow

| Tick | Event seen by the display | What should remain visible |
|---:|---|---|
| −4 | Generation A, quote a31. An explanation starts in the background. | a31 |
| −3 | A fresh acknowledgement begins generation B. | No active quote |
| 3 | A quote update supplies b21, also for 24,506,000 units. | b21 |
| 5 | The pending explanation for a31 returns. | b21. Discard the older response. |

A generation is a local label for a subscription cycle. The consumer records it when work starts and checks it together with the quote ID when text returns. A server closure, stream error or absence of a quote clears the card. A new acknowledgement also clears it.

## A deliberately small test

We used the event meanings in the [Omniston Node.js SDK guide](https://docs.ston.fi/developer-section/omniston/sdk/nodejs). Every run begins with the same old quote. A stream reset happens at tick −3. In the last three rows below, the app starts a new subscription and receives its acknowledgement at −2. An old explanation finishes at tick 0, 2, 5 or 9. A replacement quote arrives at tick 1, 3, 8 or never. Ticks specify event order only.

| Reset condition | Schedules | Last writer wins, wrong | Match generation and ID, wrong |
|---|---:|---:|---:|
| Fresh acknowledgement | 16 | 10 | 0 |
| No quote | 16 | 10 | 0 |
| Server ends stream | 16 | 10 | 0 |
| Error | 16 | 10 | 0 |
| **Total** | **64** | **40** | **0** |

For each condition, the old text survives in four runs without a replacement and overwrites a newer result in six more. The check examines the final identity displayed. During a gap a user should see “Waiting for a new quote.”

This exercise models a hypothetical consumer. All amounts and labels are invented. Live SDK behaviour, latency and customer outcomes remain to be tested. We used no accounts, assets or transactions. A useful next check is to capture the same transitions in the SDK with a controlled test transport and inspect the intermediate states, including legitimate changes within one session.
