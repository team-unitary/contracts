# Unitary contracts

[![Unitary on HEY Research Lab](https://heyresearch.xyz/api/badge/unitary)](https://heyresearch.xyz/project/unitary?utm_source=badge&utm_medium=readme)

Smart contracts for **Unitary**: one compute credit, **CC**, on Robinhood Chain. Users buy CC with USDG, ETH or stock tokens and spend it by the minute on GPU rentals and 24/7 AI agent hosting.

- 1 CC = $0.01, fixed. ERC-20, 18 decimals.
- Solidity 0.8.28, Hardhat 3, OpenZeppelin 5.
- Live on Robinhood Chain mainnet (`4663`) and testnet (`46630`).

## Contracts

| Contract | What it does |
|---|---|
| `ComputeCredit` | The CC token. Only `CreditVault` and `PayoutVault` can mint it. |
| `CreditVault` | Sells CC for USDG at 1 USDG = 100 CC. USDG goes straight to the treasury. Holds the deposit caps. |
| `PaymentRouter` | Takes ETH or an allowlisted token, swaps it to USDG on Uniswap v3 and mints CC in the same transaction. Reverts if the output is below the reviewed minimum or the quote has expired. |
| `PricingConfig` | CC-per-minute price of every GPU listing, plus the supplier share and payout settings. |
| `JobEscrow` | Locks credits for a rental, burns what was used on each settlement, and refunds the rest on close. |
| `BonusLedger` | Non-transferable bonus credits. Spent before CC, capped per day onchain. |
| `SupplierRegistry` | Community GPU nodes: owner, status and reputation. |
| `PayoutVault` | Supplier earnings. Claim as CC at once with a bonus, or as USDG after a hold period. |
| `UntrVault` | Burns UNTR from the user's wallet and mints CC at the reviewed value plus a bonus. Needs a signed quote and enforces per-deposit, daily and total caps onchain. |
| `UntrPayout` | A supplier hands in the USDG they claimed and receives UNTR at a signed quote, bounded onchain by a price floor and per-payout and daily caps. |

`contracts/mocks/` holds test doubles (USDG, stock tokens, WETH, a Uniswap v3 router and quoter). They are used on local chains and on testnet, never on mainnet.

## Life of a rental

1. The user calls `JobEscrow.openJob(listingId, minutes, specRef)`. Bonus credits are locked first, then CC.
2. While the machine runs, the settler calls `settle` every 15 minutes. Used credits are burned.
3. On stop, `closeJob` returns the unused credits and emits a `JobReceipt` event.
4. If the machine never starts, `cancelJob` refunds everything.

### Guarantees for users

- The settler can never bill more than what is locked, and never move the meter backwards.
- If the platform goes silent, the user calls `requestClose` and, 30 minutes later, `forceClose`. The remaining credits return to their wallet. This works even while the contracts are paused.
- No backend key can mint CC or move user funds.

## Roles

| Role | Can do |
|---|---|
| Admin (multisig) | Pause, set economics and caps, grant roles |
| Settler | Settle, close and cancel jobs |
| Bonus granter | Grant bonus credits, up to the daily cap |
| Oracle | Activate or pause community nodes |
| Rate setter | Write listing prices |

`scripts/handover.ts` moves every admin role to a multisig and removes the deployer. It checks the result onchain before it finishes.

## Deployments

### Mainnet (chain 4663)

| Contract | Address |
|---|---|
| ComputeCredit (CC) | `0xea54f58c35ee4524a6e72154ec12557967bc8996` |
| CreditVault | `0x1c19261bcd8f1978e743f173e3839f5d905c5246` |
| PaymentRouter | `0x46092c5a377cb7db0e5e029f462b282c98c9f6d0` |
| PricingConfig | `0x155489d514a2a303aaf8319c4ddb78092918518f` |
| JobEscrow | `0xf245dab9a6c16ef5f0e879e46371b3eeb91ad808` |
| BonusLedger | `0x3b33550f000a9c09a3db60886e31191dc4dbfd57` |
| SupplierRegistry | `0x94cc6e8ba48f8f4d97b051ca76b5232c357c7ade` |
| PayoutVault | `0x23ba1389c03037cef7895438f1fcc06b032d4728` |
| UNTR (the Unitary token) | `0x638d22df6f049a1c56abe9ab0e72a561a14a8680` |
| UntrVault | `0x77c07b2e1d34ff6a2c1ff0d1e46b4a2989ece70c` |
| UntrPayout | `0x0496c5f6eeae21a87f49d68678b27f18a71daf55` |

Full records, including the payment tokens, the Uniswap addresses and the role holders, are in [`deployments/`](deployments): `robinhoodMainnet.json` and `robinhoodTestnet.json`.

Testnet has no stock tokens and no Uniswap, so the testnet deployment uses the mocks with the same interface.

## Develop

Needs Node 24 or newer.

```bash
npm install
npx hardhat test
```

Local chain:

```bash
npx hardhat node          # terminal 1
npm run deploy:local      # terminal 2
```

After any contract change, re-export the ABIs in [`abi/`](abi):

```bash
npm run abi
```

## Deploy

Create a local settings file for the network. It is git-ignored and never committed. It holds public addresses and limits only:

| Setting | What |
|---|---|
| `RH_TESTNET_RPC_URL` / `RH_MAINNET_RPC_URL` | RPC endpoint of the network |
| `USDG_ADDRESS` | USDG token address (mainnet only; testnet deploys a mock) |
| `TREASURY_ADDRESS` | Where USDG paid for credits goes |
| `SETTLER_ADDRESS`, `BONUS_GRANTER_ADDRESS`, `ORACLE_ADDRESS`, `RATE_SETTER_ADDRESS` | The four operational roles, one address each |
| `BONUS_DAILY_CAP_CC` | Daily limit on bonus credits |
| `DEPOSIT_CAP_USDG`, `MAX_PURCHASE_USDG` | Launch deposit limits, in whole USDG (required on mainnet) |
| `MIN_PURCHASE_USDG` | Smallest deposit; leave unset for the contract default |

Write them one per line as `NAME=value` in `.env.testnet` (or `.env.mainnet`), then:

```bash
npx hardhat keystore set DEPLOYER_PRIVATE_KEY
npm run deploy:testnet
```

The deployer key lives in the Hardhat keystore, never in a file.

Before a mainnet deploy, rehearse the whole launch on an in-memory copy of mainnet. It sends nothing to the real chain and needs no key:

```bash
npx hardhat run scripts/rehearse-mainnet.ts --network mainnetFork
```

The mainnet deploy itself needs `CONFIRM_MAINNET=yes` in `.env.mainnet` and both deposit caps set.

## Layout

| Path | What |
|---|---|
| `contracts/` | Solidity sources |
| `test/` | Hardhat tests (viem + node:test) |
| `scripts/` | Deploy, mainnet rehearsal, multisig handover, ABI export |
| `abi/` | Exported ABIs for apps and backends |
| `deployments/` | Addresses per network |

## Security

To report a vulnerability, email **contact@unitary.cloud** with the subject "Security". Please do not open a public issue.

## License

Proprietary, all rights reserved. See [LICENSE](LICENSE).
