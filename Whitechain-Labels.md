# Does the store accept USDC.e?

**LabelCheck · Nomad Tech · Merchant support demo for Whitechain Sepolia**

A supplier’s order page lists USDC. A buyer sees USDC.e in a wallet. A support assistant that compares the two names literally would turn this buyer away. If it drops the suffix everywhere, it could direct the buyer to the wrong network.

## What the assistant can say

[Whitechain’s token list documentation](https://docs.whitechain.io/build/block-explorer/token-list) records two differences between the list and the contract symbols in version 1.1.0. Here is how we use that information in a simulated supplier catalog.

| Merchant record | Buyer’s display | What the assistant found | Answer |
| --- | --- | --- | --- |
| USDC | USDC.e | Whitechain Sepolia, same contract ending 8401, six decimals | The two labels refer to the same test asset. |
| USDC | USDC | Address missing | Please check the token contract before comparing these labels. |
| USDT | USDT.e | Same address text, different network | This catalog covers Whitechain Sepolia. Check the listing for your network. |
| USDT | USDT | Address belongs to the USDC listing | The name and contract disagree. Ask the catalog owner to review this row. |

**中文示例**　供应商页面写 USDC，钱包显示 USDC.e。两边都在 Whitechain Sepolia 测试网，合约地址完全一致，精度均为六位。这两个名称指向同一项测试资产。

The table shortens addresses for display. The prototype compares all 20 bytes. It never requests access to a wallet, initiates a transfer or confirms that an order was paid.

## What we tested

We crossed two merchant listings with two network IDs, three address states (either documented contract or missing), two precisions and four display labels. In these **96 synthetic cases**, exact label matching accepted 24. Of those, 22 lacked matching evidence. It also missed two supported aliases.

Our local check found four supported matches. It set aside 48 cases outside the list’s network, 16 missing an address, 24 with inconsistent metadata and four involving another asset. We varied each input evenly, so the counts describe the test grid.

## A pilot for support teams

Nomad Tech is an early-stage AI commerce infrastructure startup in Hangzhou. Our first product studies how AI systems describe and recommend products across markets. [See a public example](https://nomadtech.work.gd/cases/xiaomi/).

We propose a five-week pilot for Whitechain integrators. First, build a read-only importer with a visible list version and flag changed records. Then deliver English and Chinese support cards for all six documented testnet listings. Finally, publish a free interactive demo and report which examples still need a person. A testnet record stays on its own network. Mainnet support would require a separate, verified catalog.

Today’s prototype uses a local copy of the two documented mappings. The proposed integration is pre-launch. We share research and demonstrations while keeping product code and customer records private.
