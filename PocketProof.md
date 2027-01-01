# PocketProof · the moment a shopper returns to Android

**Nomad Tech  /  Research demo deck  /  1 January 2027**  
For mobile commerce teams using Solana Mobile Wallet Adapter (MWA). All examples use fictional orders.

## 1　Did the store accept my order?

A shopper approves a request in a wallet and comes back to a store. The app has a network status. The shop has yet to issue a receipt. An AI assistant says “Your order is confirmed.” The shopper now expects the store to fulfil it.

PocketProof checks which part of that sentence the app can support. It gives Android developers and support writers a way to rehearse the handoff in English and Chinese.

---

## 2　Follow one order through the handoff

**Demo shop 03  ·  Item P3  ·  3 units  ·  Total 375 SIM minor units**

| Evidence on return | Short English message | 中文提示 |
| --- | --- | --- |
| Wallet authorization only | Wallet connected | 钱包已连接 |
| Submitted, lookup pending | Sent. Check status before retrying. | 已发出，重试前请核对状态 |
| Successful network confirmation | Network confirmed. Waiting for store. | 网络已确认，等待商家接单 |
| Receipt shows 376 instead of 375 | Receipt details differ. Check with store. | 回执明细有差异，请联系商家核对 |
| The merchant accepts the matching order and attempt | Store accepted this order | 商家已接单 |

The last two rows are alternative outcomes. SIM is a fictional unit. A receipt from an earlier attempt goes to review even when the amount matches.

---

## 3　What the phone can observe

The [MWA reference](https://docs.solanamobile.com/get-started/react-native/mobile-wallet-adapter) describes wallet authorization and the return value of a send request. The [network status reference](https://solana.com/developers/docs/rpc/http/getsignaturestatuses) lists the result and confirmation fields.

The demo adds a synthetic merchant record. For a store acceptance message we require a successful confirmed or finalized update for the selected order and attempt, plus an affirmative receipt matching the shop, item, quantity, total and currency. On an interrupted return the app offers a status check, so the shopper can avoid sending twice.

---

## 4　Test result

Eight synthetic orders each face 16 outcomes. Each outcome has an expected disposition and two display strings.

| Display policy | Store acceptance messages | Unsupported store acceptance messages |
| --- | ---: | ---: |
| Illustrative baseline using successful confirmed or finalized network status alone | 72 | 64 |
| PocketProof with order, attempt and receipt checks | 8 | 0 |

All 128 scripted outcomes matched their specified disposition. Among the 120 other outcomes, 24 had conflicting receipt details. The longest string had 41 characters in English and 16 in Chinese. These are local rule tests with a deliberately simple comparison policy. Field accuracy, Android layout, comprehension and the frequency of each scenario remain to be measured.

---

## 5　Next experiment for Android builders

| Proposed stage | Work | Observable result |
| --- | --- | --- |
| Weeks 1–3 | Map return, stale attempt, interruption and delayed receipt events to an Android display specification. | Public report with 32 scenario walkthroughs and expected wording. |
| Weeks 4–8 | Build a closed prototype with simulated MWA callbacks. Exercise resume, interrupted returns and localized layouts. | Demonstration on two Android screen sizes with 256 synthetic order outcomes. |
| Weeks 9–12 | Repeat after corrections and compare both languages. | Public report with counts of unsupported acceptance messages, wrong-order messages, clipped text and unresolved cases. |

The proposed prototype runs without live funds, wallet access or merchant data. Developers can use the published examples to review their own copy.

---

## 6　Who would use it?

**First users** · Mobile merchants, Android QA engineers and teams writing AI support answers.  
**Commercial path** · A paid review of one merchant flow, followed by repeat checks after product or language changes.  
**Team** · Chuan Tian, founder of [Nomad Tech](https://nomadtech.work.gd/), an early-stage AI commerce infrastructure project based in Hangzhou. Our first GEO product compares commercial claims with supporting evidence. We have published 100 independent brand examples. PocketProof applies that method to the phone screen after a wallet handoff.

**Current stage** · Local research prototype. The Android build is proposed subject to funding. Public outputs cover research and demonstration cases. Product code stays private.
