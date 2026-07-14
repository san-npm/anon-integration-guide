# @heyanon/project-ophis

MEV-protected same-chain ERC-20 swaps via [Ophis](https://ophis.fi) (CoW Protocol) — gasless
at settlement, surplus returned to the trader, no sandwiching. The wallet signs a GPv2 order
with EIP-712; the Ophis partner fee + referral ride in the order's `appData`.

## Functions

- `ophisSwap` — swap one ERC-20 for another on the same chain. The agent's wallet signs the
  CoW order (EIP-712) and it settles in the next batch auction. Native ETH is not supported
  (use WETH); not for cross-chain bridging.
- `getOphisSupportedChains` — list the chains Ophis swaps are available on.

## Supported chains

The Ophis chains present in the `@heyanon/sdk` `Chain` enum: Ethereum, Optimism, BNB, Gnosis,
Polygon, Base, Arbitrum, Avalanche.

## Notes

- Reuses the audited `@ophis/agent-swap` core (`executeOphisSwap`); the adapter only maps
  `options.evm` into the SDK's wallet interface. Allowance goes through the audited
  `EVM.utils.checkToApprove`; the order is signed via `evm.signTypedDatas`.
- Fund-safety: exact-amount approval, spender is the real CoW VaultRelayer, receiver is pinned
  to the owner, and the signed order is bound to the request inside the core.
- The 1bp stablecoin↔stablecoin fee tier is DERIVED from a verified stablecoin registry (never
  a caller flag), so a mislabeled pair cannot be undercharged.
- `TEST_ENV`: this project needs a funded EVM wallet + an RPC to run a live swap end-to-end.

## Build

```bash
cd projects/ophis
pnpm install
pnpm run build
```
