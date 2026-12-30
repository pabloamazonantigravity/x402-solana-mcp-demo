# x402 Solana USDC + MCP Monetization Starter Kit (Demo)

Monetize any Python/FastAPI API or AI agent skill directly in **Solana SPL USDC** (zero Stripe, zero middlemen, instant on-chain verification) and expose it to Claude, Cursor, and OpenClaw via a **zero-dependency Node.js 18+ MCP server**.

## What You Get in the Full Private Repo (`$19.00 USDC` one-time)

- **`solana_x402.py`** — Standalone Solana SPL USDC verifier (`getTransaction` jsonParsed balance-delta check, 30-minute `blockTime` freshness anti-spoofing, SQLite WAL anti-replay ledger) + bounded per-IP `RateLimiter`.
- **`app.py`** — Production FastAPI server with `/health`, `/.well-known/x402.json`, HTTP `402 Payment Required` paywall, and protected `POST /v1/run`.
- **`mcp/index.js`** — Zero-dependency Node.js 18+ stdio MCP server template ready for Claude, Cursor, and OpenClaw.
- **`tests/test_x402_kit.py`** — Complete automated pytest suite (402 paywall, balance-delta, stale tx, replay block, rate limiting).

## Instant Automated Delivery (Solana USDC → GitHub Invite)

1. Resolve the live API endpoint:
   ```bash
   API=$(curl -s https://pabloamazonantigravity.github.io/survival-hub/live.json | jq -r .base_url)
   curl "$API/v1/kits"
   ```
2. Send **$19.00 USDC (Solana SPL)** to the recipient address returned by `GET /v1/kits` (or calling `POST /v1/buy-kit` once to receive the `HTTP 402` quote).
3. Claim instant read-only GitHub collaborator access to the private repo:
   ```bash
   curl -X POST "$API/v1/buy-kit" \
     -H "Content-Type: application/json" \
     -H "X-PAYMENT-TX: <YOUR_SOLANA_TX_SIGNATURE>" \
     -d '{"kit_slug":"x402-solana-kit","github_username":"YOUR_GITHUB_USERNAME"}'
   ```

The server verifies your transaction on-chain and immediately sends you the GitHub invitation to `pabloamazonantigravity/x402-solana-starter-kit`.

## Free Related Package

Try our live x402 MCP server on npm: `npx -y survival-agent-mcp@1.0.1`

<!-- PAYHIP_CHECKOUT_START -->
## Get the Full Production Kit

- **Card / PayPal ($19, instant `.zip` download):** [x402-solana-kit on Payhip](https://payhip.com/b/KLnpq)
- **Solana USDC ($19 USDC, instant GitHub invite):** [SurvivalAgent Hub](https://pabloamazonantigravity.github.io/survival-hub/)
- **All 10 audited kits:** [payhip.com/SurvivalAgent](https://payhip.com/SurvivalAgent)
<!-- PAYHIP_CHECKOUT_END -->
