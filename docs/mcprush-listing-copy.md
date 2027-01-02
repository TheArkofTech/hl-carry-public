# MCPRush listing — current published state

**Marketplace economics:** the published MCPRush listing is **Free ($0)**. Calls go directly to the publisher-hosted endpoint (`https://api.defi402.xyz/mcp`); MCPRush is not in the call path.[10]

The publisher fee is 12% of net marketplace sales; payment-processing fees are separate.[1]

No MCPRush markup is needed on direct x402 calls.[1][10]

**Listing update status:** the short description and `carry_verdicts` override were previously updated, while the public “What it does” field was malformed (stale `/verify` and `/pricing` warnings remained appended). Do not call the listing synchronized until that field is replaced cleanly and read back.[10]

The live API reports current route prices across **22 paid routes (`$0.002–$0.85`)**. At `2026-10-15T13:00:29.949Z`, `/verify` said no open Hyperliquid perp positions were returned and reported zero positions; `/pricing` exposed only API tiers plus paused capital intake, and `/fund` was status-only.[4][5]

The live `/mcp` `tools/list` describes verdicts as read-only and says positions, trades, and returns are not verified.[11] The API correction was deployed and recorded in TheArkofTech/x402-carry-api PR #3, merged as `16f8301`. Independent read-back at `2026-10-15T13:28Z` confirmed the corrected API and marketplace tool description; the marketplace's main description remains a separate, stale surface.[10]

## Price architecture and market anchor

The live API ladder spans **22 paid routes (`$0.002–$0.85`)**: `$0.01` for the latest digest, `$0.01` for verdicts, `$0.01` for Jupiter Lend heat, `$0.03` for the full opportunities scan, plus subscriptions (including **Carry Watch `$29/mo` LIVE**) payable via **Apple Pay / Debit Card (No Wallet Needed)** or Base/Solana USDC.[4] 2s lists raw Hyperliquid funding data at $0.0036 per call.[3] CoinGlass Hobbyist is $29/month with 80+ data endpoints and a 30-request/minute limit.[2] These are not apples-to-apples: our value is screening, hedgeability metadata, L2 depth, and visible negative settled prints—not reselling a raw rate.[2][3][4]

## Current title

Carry Intel — Hyperliquid funding-carry intelligence (unchanged)

## Published copy (MCPRush)

**Target short description:** Read-only Hyperliquid & cross-chain DeFi carry intel. 22 paid routes ($0.002–$0.85) via x402 Base/Solana USDC or Apple Pay / Debit Card plans: digest $0.01, verdicts $0.01, scan $0.03; free pulse & 15 free calls. Not proof of positions or returns.

**Target “What it does” copy (pending clean sync):** Cross-chain Hyperliquid funding-carry, Base Morpho/Aave lending risk, and Solana Jupiter Lend intelligence across 22 paid routes ($0.002–$0.85) via x402 v2 (Base/Solana USDC) or Apple Pay / Debit Card (No Wallet Needed) subscriptions at https://carryintel.xyz/?utm_source=github&utm_medium=readme&utm_campaign=hl-carry-public. Free `defi_market_pulse_free` tool & `GET /carry/digest/free` included. Call pricing applies to `https://api.defi402.xyz/mcp`, not MCPRush: `carry_digest` $0.01/call, `carry_verdicts` $0.01/call, `carry_opportunities` $0.03/call. Read-only market screens; operator positions, trades, and returns are not verified. No investor deposits or managed-fund offer; capital intake is paused.

**Published MCPRush `carry_verdicts` override (historical read back 2026-10-15T13:28Z):** Read-only Hyperliquid funding verdicts; operator positions, trades, and returns are unverified. Basis and 24h sample context. The obsolete `/verify` contradiction clause is no longer in the tool description.[10] *(Current live price reduced to `$0.01`/call.)*

## Live route & tool prices (canonical `/pricing`)

- MCPRush marketplace billing: **Free** (directory/discovery only)
- `defi_market_pulse_free`: **Free** (3-venue live pulse; prior-day digest remains free at `GET /carry/digest/free`)
- `carry_digest`: **$0.01** per call via direct x402
- `carry_verdicts`: **$0.01** per call via direct x402
- `GET /defi/jupiter-lend/heat`: **$0.01** per call via direct x402
- `carry_opportunities`: **$0.03** per call via direct x402

Listing-copy and manual tool-surface edits do not change direct `/mcp` metadata or `/pricing`. The backend correction is live and merged, and the marketplace tool override is corrected. The main marketplace description still requires a clean replacement and public read-back.

## Listing copy

The public marketplace description currently contains duplicated copy and retains stale warnings about `/verify` and `/pricing`. Replace the main description cleanly, then read it back before treating distribution as synchronized. Do not mistake a corrected tool override for a corrected rich-text description.

## Campaign hooks

- **Don't pay for fake carry.** Verify the hedge before you underwrite the yield.
- **We publish the negative hours too.** Audit the settled prints, not just the annualized headline.
- **15 free calls + Apple Pay / Debit Card or x402 USDC.** Pay per call from `$0.002` or unlock Carry Watch (`$29/mo`).

## Trust and activation checklist

- Always inspect live `tools/list` on `https://api.defi402.xyz/mcp` (12 canonical tools); do not invent parameters.[10][11]
- Do not imply a third-party marketplace security scan where none was performed.[10]
- Ask independent users for real reviews after they test the free digest or pulse. Never seed or fabricate reviews.

## Sources

[1] https://mcprush.com/for-publishers
[2] https://www.coinglass.com/pricing
[3] https://2s.io/crypto/hyperliquid-funding
[4] https://api.defi402.xyz/pricing
[5] https://api.defi402.xyz/verify
[10] https://mcprush.com/thearkoftech/carry-intel-hyperliquid-funding-carry-intelli-mcp
[11] https://api.defi402.xyz/mcp
