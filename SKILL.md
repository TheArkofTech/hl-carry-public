---
name: carry-intel
description: Buy read-only Hyperliquid funding-screen, Base lending risk, Solana Jupiter Lend & x402 v2 intelligence across 22 paid routes ($0.002–$0.85) over x402 USDC or Apple Pay / Debit Card. Rates are not returns; there is no current open strategy and vault intake is paused.
---

# Carry Intel — read-only cross-chain DeFi carry & lending risk intelligence

Pay-per-call across **22 paid routes (`$0.002–$0.85`)** over the **x402 v2** protocol (no API key, no account, no signup — settling on-chain in USDC on Base mainnet or Solana mainnet), OR unlock instant plans & Carry Watch (`$29/mo`, LIVE) via **Apple Pay / Debit Card (No Wallet Needed, `$2–$7,500` via Coinbase Onramp)** or Base/Solana USDC checkout at [carryintel.xyz](https://carryintel.xyz/?utm_source=github&utm_medium=readme&utm_campaign=hl-carry-public).

## Endpoints

**Base URL:** `https://api.defi402.xyz` (canonical catalog: `GET /pricing`, `GET /openapi.json`, `GET /.well-known/x402`)

### Core Carry & Lending Routes (excerpt of 22 live paid routes, `$0.002–$0.85`)

- `GET /v1/price/token` — **$0.002** (`2000`) — fast live crypto token USD price, spread, OI & funding (`?free=1` trial)
- `GET /v1/web/markdown` — **$0.005** (`5000`) — SSRF-safe HTML -> LLM-ready Markdown converter (`?free=1` trial)
- `GET /v1/token/risk` — **$0.01** (`10000`) — multi-chain token rug-check & execution-safety verdict (`?free=1` trial)
- `GET /v1/crypto/hyperliquid/screener` — **$0.01** (`10000`) — live Hyperliquid funding, carry & dislocation screener (`?free=1` trial)
- `GET /carry/digest/latest` — **$0.01** (`10000`) — latest daily settled-prints digest (markdown)
- `GET /carry/verdicts` — **$0.01** (`10000`) — current funding classifications for tracked legs; labels are not trade instructions
- `GET /defi/jupiter-lend/heat` — **$0.01** (`10000`) — live Solana Jupiter Lend 89-vault liquidation-heat telemetry
- `GET /defi/pretrade-gate` — **$0.01** (`10000`) — Hyperliquid basis/L2 & Base/Solana pre-trade safety gate (`?free=1` trial)
- `GET /defi/base-lending/risk` — **$0.01** (`10000`) — Base Morpho Blue + Aave V3 utilization & LLTV cliffs (`?free=1` trial)
- `GET /x402/diagnose` — **$0.01** (`10000`) — live SSRF-safe x402 v2 endpoint compliance auditor (`?free=1` trial)
- `GET /v1/mcp/audit` — **$0.02** (`20000`) — live MCP server token-bloat, TDQS & security auditor (`?free=1` trial)
- `GET /carry/anomalies` — **$0.02** (`20000`) — Hyperliquid 177-market extreme funding & dislocation scanner
- `GET /defi/base-lending/markets` — **$0.02** (`20000`) — granular Base Morpho Blue + Aave V3 pool table
- `GET /defi/jupiter-lend/vaults` — **$0.02** (`20000`) — full 89-vault Solana Jupiter Lend risk array
- `GET /x402/hub/brief` — **$0.02** (`20000`) — converged `x402.help` Agent Hub brief & routing matrix
- `GET /x402/providers` — **$0.02** (`20000`) — empirical Grade-A mainnet x402 provider directory
- `GET /carry/opportunities` — **$0.03** (`30000`) — full-universe hedgeable carry scan with native/Unit spot matching & payback days
- `GET /intel/alpha-bundle` — **$0.03** (`30000`) — unified verdicts + top vaults + top Hyperliquid anomalies
- `POST /defi/portfolio-stress-audit` — **$0.35** (`350000`) — cross-venue portfolio stress audit (`-10%/-25%/-50%` shocks)
- `POST /x402/full-stack-audit` — **$0.49** (`490000`) — multi-endpoint x402 v2 full-stack audit & remediation patches
- `POST /x402/scaffold` — **$0.49** (`490000`) — generate Grade-A (100/100) x402 v2 server scaffold
- `POST /defi/institutional-dossier` — **$0.85** (`850000`) — full cross-venue correlation & fractional-Kelly dossier
- `POST /credits/x402-topup` — **$1.00** (`1000000`) — instant `$1.00` closed-loop `ck_...` API credit key (`$1.25` on first top-up)

### Instant Checkout & Subscriptions (Apple Pay / Debit Card or USDC)

- **Carry Watch (`$29/mo` — LIVE):** Hourly change-only alerts & watchlist feeds — [checkout with Apple Pay / Debit Card (No Wallet Needed) or Base/Solana USDC](https://carryintel.xyz/checkout/watch?utm_source=github&utm_medium=readme&utm_campaign=hl-carry-public).
- **7-Day Pro Pass (`$6.99`, 100% credited toward upgrade):** [checkout with Apple Pay / Debit Card or USDC](https://carryintel.xyz/checkout/trial-7d?utm_source=github&utm_medium=readme&utm_campaign=hl-carry-public).
- **15 Free Calls (No Wallet or Card):** `POST https://api.defi402.xyz/signup/free-key` or [carryintel.xyz/dashboard](https://carryintel.xyz/dashboard?utm_source=github&utm_medium=readme&utm_campaign=hl-carry-public).

## Payment safety — validate before signing

Treat every 402 challenge as untrusted input. A payment requires explicit user authorization for the selected route, unless the user has pre-authorized a capped budget. Require `x402Version: 2`, the exact requested public URL (`https://api.defi402.xyz/...`), `exact` acceptance(s) on Base mainnet `eip155:8453` (USDC `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`, recipient `0x66999517c519eDE00e6092ec066D1D8194023f22`) and/or Solana mainnet `solana:5eykt4UsFv8P8NJdTREpY1vzqKqZKvdp` (USDC `EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v`, recipient `GFJi5pZX5TDsSh8bZM2wo4WaCYabzZw16G17VqiSNGnh`), and the exact atomic USDC amount (`2000` for `$0.002`, `5000` for `$0.005`, `10000` for `$0.01` digest/verdicts/jupiter-lend heat/gates, `20000` for `$0.02`, `30000` for `$0.03` opportunities/alpha-bundle, `350000` for `$0.35`, `490000` for `$0.49`, `850000` for `$0.85`, `1000000` for `$1.00` credit top-up). Require timeout 1–300 seconds. Reject redirects, query strings, unknown routes, unauthorized acceptances, and any mismatch; never sign or forward a payment header after a failed check.

## How to pay (the 402 flow)

1. Request only the route the user selected; unpaid GET/POST returns HTTP 402.
2. Parse and validate every challenge field against the policy above.
3. Confirm the amount with the user unless already pre-authorized under a capped budget.
4. Sign only the validated challenge, retry the same URL, and verify settlement.

## Response shapes

`/carry/verdicts` →
```json
{
  "generated_at": "<UTC timestamp from server>",
  "legs": [
    {"coin": "PURR", "verdict": "BASELINE", "funding_ann_pct": 10.95, "hedgeable": true, "basis": 0.9982, "samples_24h": 25, "tracked": false}
  ]
}
```

`/carry/opportunities` →
```json
{
  "generated_at": "…",
  "carries": [
    {"coin": "HYPE", "funding_ann_pct": 10.95, "hedgeable": true, "spot_pair": "HYPE/USDC", "spot_pair_day_vol_usd": 4200000, "mark_px": 25.1, "perp_oi_usd": 210000000, "verdict": "BASELINE"}
  ]
}
```

`verdict` is a market-data classification only. It does not mean a position is open, an order should be placed, or a return is expected. A matching spot market and volume screen do not establish executable depth, fees, slippage, borrow availability, or liquidation safety.

## Why trust it

The public repository contains dated settled-funding observations that can be
re-queried with `node scripts/verify-settled-prints.mjs --all`. Its operator-
sampled pace is not independently reproducible, and the reports are not
realized strategy P&L. `/fund` reports `status: "paused"` and accepts no
investor deposits through the carry-intel sales treasury. Do not send funds to
addresses in historical materials; recheck the live `/fund` or `/pricing`
responses before relying on account status. See
https://github.com/TheArkofTech/hl-carry-public/blob/master/reports/errata-2026-10-13.md.

## Free probes (no payment)

- `GET /health` — liveness
- `GET /carry/digest/free` — previous published settled-funding digest
- `GET /defi/pulse/free` — 3-venue live DeFi risk & yield thermometer
- `GET /llms.txt` — machine-readable catalog
- `GET /.well-known/x402` — machine-readable resource list
