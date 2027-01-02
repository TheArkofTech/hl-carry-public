# Carry Intel — Hyperliquid funding and hedgeability screen

## Funding rates are public. False hedges are expensive.

Carry Intel is a **read-only market-data service** for agents and quants screening Hyperliquid funding, Base Morpho/Aave lending risk, and Solana Jupiter Lend vaults across **22 paid routes (`$0.002–$0.85`)**. It separates the protocol's default funding floor from above-floor observations, checks for a matching spot market and a minimum 24-hour pair-volume threshold, and exposes settled funding prints—including negative hours.

**Try the data first:** [open a free, older dated settled-funding digest](https://api.defi402.xyz/carry/digest/free?utm_source=github&utm_medium=readme&utm_campaign=hl-carry-public) (no wallet, sign-in, or payment), call `defi_market_pulse_free` on the canonical remote MCP server (`https://api.defi402.xyz/mcp`), append `?free=1` on 9 micro-routes, or mint a **15-free-call starter key** (`POST https://api.defi402.xyz/signup/free-key`). Web portals & instant checkout (**Apple Pay / Debit Card — No Wallet Needed, `$2–$7,500` via Coinbase Onramp**, plus 1-click **Base & Solana USDC**, promo `LAUNCH25` -25%): [carryintel.xyz](https://carryintel.xyz/?utm_source=github&utm_medium=readme&utm_campaign=hl-carry-public), [defi402.xyz](https://defi402.xyz/?utm_source=github&utm_medium=readme&utm_campaign=hl-carry-public), and [x402.help](https://x402.help/?utm_source=github&utm_medium=readme&utm_campaign=hl-carry-public). Check the dated negative prints and limitations before choosing the latest `$0.01` digest, `$0.01` verdicts, `$0.01` Jupiter Lend liquidation heat, or `$0.03` spot-screened opportunity scan. The free sample is not a position, trade, or return report.

The product is the filter and the audit trail, not the raw funding rate. **Funding rates are not returns.** An annualized funding quote is not realized portfolio P&L; a spot/perp pair is not risk-free, and this screen does not model execution depth, fees, slippage, borrow, liquidation, or venue risk.

**Carry Watch (`$29/mo`) is now LIVE:** Subscribe to change-only funding & liquidation alerts without repeatedly polling — instant checkout via **[Apple Pay / Debit Card (No Wallet Needed) or Base/Solana USDC](https://carryintel.xyz/checkout/watch?utm_source=github&utm_medium=readme&utm_campaign=hl-carry-public)** (also see the [`$6.99` 7-Day Pro Pass](https://carryintel.xyz/checkout/trial-7d?utm_source=github&utm_medium=readme&utm_campaign=hl-carry-public) and [background scope notes](docs/carry-watch-pilot.md)).

For custom enterprise archive licensing or SLA evaluation, [open a public, contact-only commercial inquiry](https://github.com/TheArkOfTech/hl-carry-public/issues/new?template=commercial-contact.yml). Do not include confidential information or payment details; private onboarding requires a separately verified channel.

## Current product and pricing (22 Paid Routes, `$0.002–$0.85`)

### Canonical MCP Tools (`https://api.defi402.xyz/mcp` — 12 tools; plus 6 tools at `https://x402.help/mcp`)

| MCP Tool / Route | Current price | What it returns |
|---|---:|---|
| `defi_market_pulse_free` (`GET /defi/pulse/free`) | Free | Live 3-venue DeFi carry & lending risk pulse (Hyperliquid, Base, Solana) |
| `billing_check_balance` / `billing_claim_credits` | Free | Self-serve closed-loop credit-key balance & on-chain USDC claim |
| `GET /v1/price/token` | $0.002/call | Fast `<50ms` live crypto token USD price, spread, OI & funding (`?free=1` trial) |
| `GET /v1/web/markdown` | $0.005/call | SSRF-pinned clean HTML -> LLM-ready Markdown converter (`?free=1` trial) |
| `carry_digest` (`GET /carry/digest/latest`) | $0.01/call | Latest daily settled-prints funding digest |
| `carry_verdicts` (`GET /carry/verdicts`) | $0.01/call | Funding classifications, basis gates, and L2/7d/30d execution intel |
| `GET /defi/jupiter-lend/heat` | $0.01/call | Live Solana Jupiter Lend 89-vault liquidation-heat telemetry |
| `defi_pretrade_gate` (`GET /defi/pretrade-gate`) | $0.01/call | Deterministic Hyperliquid pre-trade hedge/L2 slippage & Base/Solana safety gate |
| `GET /defi/base-lending/risk` · `/v1/token/risk` · `/v1/crypto/hyperliquid/screener` · `/x402/diagnose` | $0.01/call | Base Morpho/Aave risk, multi-chain token risk, HL screener & x402 v2 auditor |
| `carry_anomalies` (`GET /carry/anomalies`) | $0.02/call | Hyperliquid 177-market extreme funding & mark-vs-oracle dislocations |
| `base_lending_markets` (`GET /defi/base-lending/markets`) | $0.02/call | Granular per-pool Base Morpho Blue & Aave V3 borrow/supply table |
| `jupiter_lend_vaults` (`GET /defi/jupiter-lend/vaults`) | $0.02/call | Full 89-vault Solana Jupiter Lend sorted risk table |
| `GET /v1/mcp/audit` · `/x402/hub/brief` · `/x402/providers` | $0.02/call | MCP server token-bloat/TDQS auditor, Agent Hub brief & Grade-A provider directory |
| `carry_opportunities` (`GET /carry/opportunities`) | $0.03/call | Full-universe candidate scan with native/Unit spot matching, L2 depth, and payback days |
| `GET /intel/alpha-bundle` | $0.03/call | Unified verdicts + top-5 Jupiter Lend vaults + top-10 HL anomalies |
| `defi_portfolio_stress_audit` (`POST /defi/portfolio-stress-audit`) | $0.35/call | Cross-venue DeFi portfolio stress audit (`-10%/-25%/-50%` shocks) |
| `POST /x402/full-stack-audit` · `POST /x402/scaffold` | $0.49/call | Multi-endpoint x402 v2 full-stack audit & Grade-A server scaffold generator |
| `defi_institutional_dossier` (`POST /defi/institutional-dossier`) | $0.85/call | Full cross-venue correlation regime & fractional-Kelly sizing blueprint |

The API's direct x402 v2 ladder spans **22 paid routes (`$0.002–$0.85`)** plus instant `$1.00` closed-loop credit top-up (`POST /credits/x402-topup`, `$1.25` on first top-up), settling in USDC on Base mainnet (`eip155:8453`) or Solana mainnet.[4] Human plans (**Carry Watch `$29/mo`**, **`$6.99` 7-Day Pro Pass**, **`$19/mo` Agent Hub**, **`$149/mo` Pro**, **`$299/mo` Whitelabel**, **`$399/mo` Enterprise Desk**) accept **Apple Pay / Debit Card (No Wallet Needed, `$2–$7,500` via Coinbase Onramp)** or 1-click **Base / Solana USDC** checkout.

The MCPRush listing is already **Free ($0)** with no paid plan; its live page says the publisher endpoint is outside the marketplace path and MCPRush cannot bill for calls.[10]

MCPRush's 12% platform fee is on net marketplace sales, with processing fees separate; it does not apply to these direct x402 calls.[1][10]

MCPRush's short description, route prices, and `carry_verdicts` tool override were previously updated; its long “What it does” field still contains duplicated stale `/verify` and `/pricing` warnings. See [the listing read-back and target copy](docs/mcprush-listing-copy.md).[10]

An unpaid request to a paid route returns an HTTP 402 challenge. A client must independently validate the exact route and amount and obtain authorization before signing; the API does not silently charge a wallet.

## Current status — do not confuse the data service with a fund

- At `2026-10-15T13:46:15.370Z`, the live [`/verify` response](https://api.defi402.xyz/verify) said no open Hyperliquid perp positions were returned and exposed an empty `live_now.perp_positions` list. This is a time-bounded account snapshot, not proof of a carry strategy, trades, or returns.[5]
- The live `/mcp` `tools/list` describes verdicts as read-only and says operator positions, trades, and returns are not verified.[11] `/pricing` lists data-access tiers and sets `fund_intake.status` to `paused`; `/fund` is status-only and says no investor deposits are accepted.[4][5] The API correction shipped in x402-carry-api PR #3 (`16f8301`). **Do not send funds** to addresses found in older commits or reports.
- `carry-exec.mjs` is a dry-run planner. Its live order-submission path exits with status 2; it does not place trades.
- The API's [`/pricing`](https://api.defi402.xyz/pricing) endpoint sells data access only and explicitly pauses capital intake; `/fund` returns status, not a deposit route.[4][5] The old vault proposal remains withdrawn. See [verification boundaries](docs/verification.md) and [MCPRush's separate listing-copy status](docs/mcprush-listing-copy.md).

## What this repository can prove

- The `settled prints` rows in `reports/YYYY-MM-DD.md` can be independently re-queried from Hyperliquid's public `fundingHistory` API.[7] Run `node scripts/verify-settled-prints.mjs --all` to check each reported rate, print count, and negative-hour count.
- The historical watchdog sample pace is operator telemetry; its raw state file is not published here, so those sample values are not independently reproducible from this repository.
- The historical `180d avg` values were hard-coded without the underlying series and are withdrawn. The `DEPLOY`/`HOLD` tags were model-screen labels, not proof of executed orders. See the [2026-10-13 errata](reports/errata-2026-10-13.md).
- `reports/reserves-*.md` are dated account-balance snapshots, **not** an independent proof of reserves, client AUM, or strategy returns.

## Connect

The canonical remote MCP endpoint is `https://api.defi402.xyz/mcp` (12 tools; companion 6-tool x402 compliance server at `https://x402.help/mcp`). `tools/list` and `defi_market_pulse_free` are available without payment. Paid tool calls return the x402 challenge for their published route price, or accept OAuth 2.1 / `Bearer ck_...` / `Bearer sk_sub_...` keys (provisioned via **Apple Pay / Debit Card** or **Base / Solana USDC**).

```json
{"mcpServers":{"carry-intel":{"url":"https://api.defi402.xyz/mcp"}}}
```

The separate read-only Carry Console MCP App [12][13] is available at `https://api.defi402.xyz/mcp/carry-console`:

```json
{"mcpServers":{"carry-console":{"url":"https://api.defi402.xyz/mcp/carry-console"}}}
```

Its `carry_opportunities_ui` tool renders the same **$0.03** scan.[12][4] Discovery is free. The current tool schema accepts only a `ui_refresh` interaction; payment authorization travels through the HTTP `PAYMENT-SIGNATURE` header (or `Authorization: Bearer ck_...` / `sk_sub_...`), never tool arguments.[12][13] The app does not sign payments or execute trades.[13]

## Verification commands

```sh
curl -fsS https://api.defi402.xyz/verify
node scripts/verify-settled-prints.mjs 2026-10-12
node scripts/verify-settled-prints.mjs --all
node --test test/*.test.mjs
node scripts/validate-public.mjs
```

The settled-print verifier makes public read-only data requests. It does not access keys, wallets, paid endpoints, or trading routes. `docs/verification.md` describes the evidence boundaries and known API-copy mismatch.

## Licensing

This repository has no root open-source license; public visibility does not grant reuse rights. See [license status](LICENSE-STATUS.md). The paid API response terms are published at <https://api.defi402.xyz/license>.

## Sources

[1] https://mcprush.com/for-publishers
[4] https://api.defi402.xyz/pricing
[5] https://api.defi402.xyz/verify
[7] https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/api/info-endpoint/perpetuals
[10] https://mcprush.com/thearkoftech/carry-intel-hyperliquid-funding-carry-intelli-mcp
[11] https://api.defi402.xyz/mcp
[12] https://api.defi402.xyz/mcp/carry-console
[13] https://github.com/TheArkofTech/x402-carry-api/blob/main/apps/carry-console/src/server.mjs
[14] https://x402.help/?utm_source=github&utm_medium=readme&utm_campaign=hl-carry-public
[15] https://defi402.xyz/?utm_source=github&utm_medium=readme&utm_campaign=hl-carry-public
[16] https://carryintel.xyz/?utm_source=github&utm_medium=readme&utm_campaign=hl-carry-public
