# Carry Intel — Hyperliquid funding and hedgeability screen

## Funding rates are public. False hedges are expensive.

Carry Intel is a **read-only market-data service** for agents screening Hyperliquid funding. It separates the protocol's default funding floor from above-floor observations, checks for a matching spot market and a minimum 24-hour pair-volume threshold, and exposes settled funding prints—including negative hours.

**Try the data first:** [open a free, older dated settled-funding digest](https://api.defi402.xyz/carry/digest/free?src=github) (no wallet, sign-in, or payment). It serves the previous published report, which need not be yesterday's calendar date; read the date in the response. Agents can instead call `carry_free_sample` on the remote MCP server (`https://api.defi402.xyz/mcp`). Web portals & docs: [x402.help](https://x402.help) (converged x402 v2 troubleshooting desk & `$19/mo` Agent Hub), [defi402.xyz](https://defi402.xyz), and [carryintel.xyz](https://carryintel.xyz). Check the dated negative prints and limitations before choosing the latest `$0.01` digest, `$0.01` pre-trade gate, `$0.01` x402 diagnostics, `$0.02` verdicts/anomalies/Jupiter Lend heat, `$0.03` full 89-vault risk table, or `$0.05` spot-screened opportunity scan & alpha bundle. The free sample is not a position, trade, or return report.

The product is the filter and the audit trail, not the raw funding rate. **Funding rates are not returns.** An annualized funding quote is not realized portfolio P&L; a spot/perp pair is not risk-free, and this screen does not model execution depth, fees, slippage, borrow, liquidation, or venue risk.

**Would you pay for change-only alerts instead of repeatedly polling?** [Carry Watch founding-pilot interest test](docs/carry-watch-pilot.md) states the proposed scope and test price. It is **not** an active subscription; no money, keys, or deposits are requested.

For credit-key or enterprise evaluation, [open a public, contact-only commercial inquiry](https://github.com/TheArkOfTech/hl-carry-public/issues/new?template=commercial-contact.yml). Do not include confidential information or payment details; private onboarding requires a separately verified channel.

## Current product and pricing

| Tool | Current price | What it returns |
|---|---:|---|
| `carry_free_sample` | Free | Previous published digest (dated; not necessarily yesterday) |
| `carry_claim_credits` | Free | Self-serve closed-loop credit-key instructions & Solana USDC claim |
| `carry_digest` | $0.01/call | Latest digest |
| `defi_pretrade_gate` | $0.01/call | Deterministic Hyperliquid pre-trade hedge/L2 slippage & Solana mint safety gate |
| `x402_diagnose` | $0.01/call | Live SSRF-safe x402 v2 endpoint & PAYMENT-REQUIRED compliance auditor (`x402.help/diagnose`) |
| `x402_hub_brief` | $0.02/call | Converged `x402.help` Agent Hub intelligence brief & routing matrix |
| `carry_verdicts` | $0.02/call | Funding classifications, basis gates, and L2/7d/30d execution intel |
| `carry_anomalies` | $0.02/call | Hyperliquid 177-market extreme funding & mark-vs-oracle dislocations |
| `jupiter_lend_heat` | $0.02/call | Live Solana Jupiter Lend 89-vault liquidation-heat telemetry |
| `jupiter_lend_vaults` | $0.03/call | Full 89-vault Solana Jupiter Lend sorted risk table |
| `carry_opportunities` | $0.05/call | Full-universe candidate scan with native/Unit spot matching, L2 depth, and payback days |
| `intel_alpha_bundle` | $0.05/call | Unified verdicts + top-5 Jupiter Lend vaults + top-10 HL anomalies |

The API's current direct x402 ladder is 1¢, 2¢, and 5¢ per call (plus instant $1.00 closed-loop credit top-up at `POST /credits/x402-topup`), settling in USDC on Base mainnet (`eip155:8453`) or Solana mainnet.[4]

The MCPRush listing is already **Free ($0)** with no paid plan; its live page says the publisher endpoint is outside the marketplace path and MCPRush cannot bill for calls.[10]

MCPRush's 12% platform fee is on net marketplace sales, with processing fees separate; it does not apply to these direct x402 calls.[1][10]

MCPRush's short description, route prices, and `carry_verdicts` tool override are current; its long “What it does” field still contains duplicated stale `/verify` and `/pricing` warnings. See [the listing read-back and target copy](docs/mcprush-listing-copy.md).[10]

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

The remote MCP endpoint is `https://api.defi402.xyz/mcp` (also accessible via `https://x402.help/mcp`). `tools/list` and the free sample are available without payment. Paid tool calls return the x402 challenge for their published route price (or accept `Bearer ck_...` / Polar `Bearer sk_sub_...` keys).

```json
{"mcpServers":{"carry-intel":{"url":"https://api.defi402.xyz/mcp"}}}
```

The separate read-only Carry Console MCP App [12][13] is available at `https://api.defi402.xyz/mcp/carry-console`:

```json
{"mcpServers":{"carry-console":{"url":"https://api.defi402.xyz/mcp/carry-console"}}}
```

Its `carry_opportunities_ui` tool renders the same **$0.05** scan.[12][4] Discovery is free. The current tool schema accepts only a `ui_refresh` interaction; payment authorization travels through the HTTP `PAYMENT-SIGNATURE` header (or `Authorization: Bearer ck_...`), never tool arguments.[12][13] The app does not sign payments or execute trades.[13]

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
[14] https://x402.help
[15] https://defi402.xyz
[16] https://carryintel.xyz
