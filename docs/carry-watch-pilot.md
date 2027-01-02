# Carry Watch — $29/month (LIVE)

**Status Update:** The original Carry Watch founding-pilot interest test has graduated into a **LIVE `$29/month` subscription** — instant checkout via **[Apple Pay / Debit Card (No Wallet Needed, `$2–$7,500` via Coinbase Onramp) or Base/Solana USDC](https://carryintel.xyz/checkout/watch?utm_source=github&utm_medium=readme&utm_campaign=hl-carry-public)** (promo `LAUNCH25` for -25%). Carry Watch alerts operators when a *rare, on-venue spot-screened funding regime* or lending risk state changes, rather than requiring repeated polling of an unchanged screen. It does not manage capital or place trades.

## Why an alert, not another funding dashboard?

Hyperliquid publishes current perp funding, spot metadata, and spot asset contexts through its Info API. Funding settles hourly.[1][2][3] The rate is public; the useful work is removing false positives, showing why a candidate failed, and noticing when that answer changes.

**Dated example, not a live quote:** at **2026-10-15 18:59:01 UTC**, a read-only Carry Intel scan observed **153 perps with positive current funding** on Hyperliquid's first perp DEX. **151** did not pass *our specific on-Hyperliquid USDC-quoted spot-pair and ≥$10,000 24-hour pair-volume screen*. The remaining **two** (PURR and HYPE) showed **10.95% simple annualized current funding**, both classified `BASELINE`; **zero** passed the current `EDGE` threshold of **11.95% simple annualized**. This is one instantaneous observation, not a historical frequency estimate. It does **not** rule out a hedge on another venue or at another time. The screen does not measure book depth, fees, slippage, borrow, liquidation, or venue risk.

Method for that snapshot: fetch `metaAndAssetCtxs`, `spotMeta`, and `spotMetaAndAssetCtxs`; retain positive current perp funding; match the perp base name to a USDC spot pair; require at least $10,000 reported 24-hour spot-pair notional volume; calculate simple annualized funding as `hourly_rate × 24 × 365 × 100`. The metadata and spot-context response types are documented by Hyperliquid.[2][3] The numerical counts above came from the read-only scan at the stated timestamp; they are not a prediction or an executed trade.

## Available Today

| Self-Serve x402 API (22 Paid Routes, `$0.002–$0.85`) | Carry Watch `$29/month` (**LIVE**) |
| --- | --- |
| [Free older dated settled digest](https://api.defi402.xyz/carry/digest/free?utm_source=github&utm_medium=readme&utm_campaign=hl-carry-public), `?free=1` daily trial, or 15-free-call key (`POST /signup/free-key`). | Change-only alerts across Hyperliquid carry regimes, Base lending cliffs, and Solana Jupiter Lend vaults. |
| `$0.01` latest digest, `$0.01` verdicts, `$0.01` Jupiter Lend heat, `$0.03` opportunity scan via x402 Base/Solana USDC.[7] | Pay via **Apple Pay / Debit Card (No Wallet Needed)** or Base/Solana USDC at [carryintel.xyz/checkout/watch](https://carryintel.xyz/checkout/watch?utm_source=github&utm_medium=readme&utm_campaign=hl-carry-public). |
| Read-only gross funding, native/Unit spot matching, L2 depth, and Maker 11 vs Taker 23 bps payback estimates. | Try full Pro access first with the [`$6.99` 7-Day Pro Pass](https://carryintel.xyz/checkout/trial-7d?utm_source=github&utm_medium=readme&utm_campaign=hl-carry-public) (100% credited toward upgrade). |

## Feedback & Custom Watch Requests

To suggest new alert triggers or request custom enterprise delivery, [open a **public Carry Watch inquiry**](https://github.com/TheArkOfTech/hl-carry-public/issues/new?template=carry-watch-pilot.yml). GitHub issues are visible to everyone: **do not post wallet addresses, keys, API tokens, notional, positions, order details, confidential strategy information, or funds.**

Current funding rates are not realized returns; no positions, trades, or investment results are being represented.

## Sources

[1] https://hyperliquid.gitbook.io/hyperliquid-docs/trading/funding
    > "The funding rate on Hyperliquid is paid every hour."
[2] https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/api/info-endpoint/perpetuals
    > "Retrieve perpetuals asset contexts (includes mark price, current funding, open interest, etc.)"
[3] https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/api/info-endpoint/spot
    > "Retrieve spot asset contexts"
[7] https://api.defi402.xyz/pricing
    > Canonical live pricing catalog (22 paid routes, `$0.002–$0.85`, plus Apple Pay / Debit Card & USDC plans)
