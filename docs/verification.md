# Verification boundaries

Carry Intel sells a read-only screen over public Hyperliquid, Base lending, and Solana Jupiter Lend data. This repository is useful only if its claims stay narrower than its evidence.

## What can be reproduced

The `settled prints` rows in `reports/YYYY-MM-DD.md` come from Hyperliquid's public `fundingHistory` endpoint.[7] Re-query one day and compare every printed annualized rate, print count, and negative-print count:

```sh
node scripts/verify-settled-prints.mjs 2026-10-12
node scripts/verify-settled-prints.mjs --all
```

The verifier makes unauthenticated public API requests. It does not access a wallet, sign a challenge, transfer funds, or place trades. Annualized rate is `mean(hourly fundingRate) × 24 × 365 × 100`; it is not portfolio return.

## What this repository does not prove

- The hourly watchdog samples are stored in the operator's private state file, not in this repository. Their per-day sample pace cannot be independently rebuilt from this tree.
- `carry-monitor.mjs`, `funding-digest.mjs`, and `x409-fingerprint.mjs` require an explicit `CARRY_STATE_FILE` pointing to that private file. No operator state is bundled, and these scripts do not establish live positions or trade execution.
- The historical `180d avg` values were hard-coded in the report generator and the underlying 180-day series was not published. Those values are withdrawn as evidence; see [the 2026-10-13 errata](../reports/errata-2026-10-13.md).
- A funding rate is not an executed return. These reports do not include a complete, account-level ledger of fills, fees, slippage, spot borrow, liquidation risk, or realized P&L.
- The `reports/reserves-*.md` files are dated account-balance snapshots. They are not an independent audit, proof of client assets, or client AUM.
- `carry-exec.mjs` is a dry-run planner. Its live order-submission path exits with status 2; it does not trade.
- The separate vault proposal is inactive. `aum-ledger.json` records paused intake, no depositors, and zero recorded deposits. Do not send funds to any address shown in historical Git commits or reports.

## Current-state check

The live `/verify` endpoint re-queries public Hyperliquid and Solana APIs. At `2026-10-15T13:46:15.370Z`, it returned the claim “No open Hyperliquid perp positions were returned for the operator address at verification time” with an empty `live_now.perp_positions` list.[5] This is a time-bounded account snapshot; the response caveat says it does not verify a carry strategy, trades, or returns. The live `/mcp` `tools/list` now describes verdicts as read-only and says positions, trades, and returns are not verified.[11] The API correction merged as x402-carry-api PR #3 (`16f8301`). Re-run `/verify` before relying on later account-state claims:

```sh
curl -fsS https://api.defi402.xyz/verify
```

The current `/pricing` response offers **22 paid routes (`$0.002–$0.85`)** including `$0.01` for the latest digest, `$0.01` for verdicts, `$0.01` for Jupiter Lend heat, and `$0.03` for the opportunities scan (plus subscriptions such as **Carry Watch `$29/mo`** via Apple Pay / Debit Card or Base/Solana USDC); `fund_intake.status` is `paused`. `/fund` returns paused status and accepts no investor deposits.[4][5] The live tool descriptions and these funding boundaries were read back after PR #3 deployed. These endpoints are dynamic; a prior snapshot does not prove later positions or returns. The MCPRush listing is an independent surface whose long rich-text description still contains stale `/verify` and `/pricing` warnings; see [the listing read-back](mcprush-listing-copy.md).

## Licensing

This repository has no root `LICENSE` file. Public visibility does not grant a reuse license. Paid API responses are governed by the live [Carry-Intel Proprietary Data License](https://api.defi402.xyz/license). Hyperliquid's raw funding facts remain independently retrievable from its public API.

## Sources

[4] https://api.defi402.xyz/pricing
[5] https://api.defi402.xyz/verify
[7] https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/api/info-endpoint/perpetuals
[11] https://api.defi402.xyz/mcp
