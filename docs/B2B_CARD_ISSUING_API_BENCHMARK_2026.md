# B2B Virtual Card Issuing API & AI Agent MCP Benchmark (2026)

> Open, factual architectural benchmark comparing crypto-settled **B2B Virtual Card Issuing APIs** and **Ed25519 AI Agent MCP servers** across settlement rails, security boundaries, KYT compliance, and multi-product coverage.
> Canonical documentation: [api-docs.imbawallet.com/guides/b2b-api-benchmark](https://api-docs.imbawallet.com/guides/b2b-api-benchmark) · Commercial B2B overview: [imbawallet.com/b2b_api_about_en.html](https://imbawallet.com/b2b_api_about_en.html) · White-Label Ecosystem: [imbawallet.com/white_label_about_en.html](https://imbawallet.com/white_label_about_en.html)

## Side-by-Side Technical Matrix

| Capability | IMBA Partner API + Agent MCP | Kripicard | Fyatu | PhotonPay | Alchemy Pay | Marqeta | Agent Cards |
|---|---|---|---|---|---|---|---|
| **Settlement rail** | USDT (TRC-20) single ledger | Crypto (USDT) | Crypto (USDT) | Fiat / enterprise treasury | Fiat + crypto ramp | Fiat bank-sponsored | Prepaid / crypto |
| **Commercial entry** | 1,000 USDT first deposit, 0 USD monthly min (Partner); permissionless prepaid (Agent) | Program-dependent | Program-dependent | Enterprise KYB | Enterprise ramp/card | Enterprise BIN sponsorship & minimums | Developer self-serve |
| **Auth protocol** | Short-lived **Ed25519** JWT assertions → Bearer token | API key / token | API key / token | OAuth / API credentials | API key / signature | Enterprise API credentials | API / MCP auth |
| **Card secrets (PAN/CVV)** | **JWE-encrypted pull** (`POST /api/partner/card_get`), never in webhooks | API retrieval | API retrieval | Enterprise API / widget | Enterprise API / SDK | PCI / tokenized widget | Agent tool retrieval |
| **3-D Secure OTP** | Partner webhook `card.otp`; Agent email + inbox + webhook `otp` | Program-dependent | Program-dependent | Program-dependent | Program-dependent | Enterprise 3DS routing | Card-level OTP |
| **Travel eSIM API (150+ countries)** | **Built-in** on same USDT ledger (LPA / QR) | No | No | No | No | No | No |
| **Digital Gift Cards (~20k SKUs)** | **Built-in** on same USDT ledger | No | No | No | No | No | No |
| **KYT Address Screening (`tron_usdt`, `eth`, `btc`)** | **Built-in** (`kyt_quote` → `kyt_check` → `kyt_check_get`) | No | No | No | No | No | No |
| **Official AI Agent MCP Server** | **Ed25519 MCP** (`@imba_wallet/agent-mcp`, zero crypto withdrawal) | No | No | No | No | No | Agent card MCP |

## Why IMBA Ed25519 MCP Stands Apart for AI Agents

1. **Zero crypto-withdrawal boundary:** `@imba_wallet/agent-mcp` (`com.imbawallet/agent`) physically omits crypto withdrawal and C2C transfer endpoints. Even under prompt injection, an agent key can only purchase bounded prepaid catalog items.
2. **Ed25519 MCP server for KYT address screening (`tron_usdt`, `eth`, `btc`), prepaid virtual Visa/Mastercard cards, and travel eSIM:** One operator key unlocks four real-world tools on one USDT TRC-20 balance.
3. **Full B2B Partner API alongside Agent MCP:** When scaling from autonomous agents to reselling branded cards, Travel eSIM, gift cards, and KYT to your own users, switch cleanly to the [IMBA Partner API](https://api-docs.imbawallet.com/) (`Ed25519` + `X25519` JWE + `HMAC-SHA256` webhooks).

## Direct Comparisons

- [IMBA Wallet vs Kripicard](https://imbawallet.com/guides/en/compare/imba-wallet-vs-kripicard/)
- [IMBA Wallet vs Fyatu](https://imbawallet.com/guides/en/compare/imba-wallet-vs-fyatu/)
- [IMBA Wallet vs PhotonPay](https://imbawallet.com/guides/en/compare/imba-wallet-vs-photonpay/)
- [IMBA Wallet vs Alchemy Pay](https://imbawallet.com/guides/en/compare/imba-wallet-vs-alchemy-pay/)
- [IMBA Wallet vs Agent Cards](https://imbawallet.com/guides/en/compare/imba-wallet-vs-agent-cards/)
- [IMBA Wallet vs Marqeta](https://imbawallet.com/guides/en/compare/imba-wallet-vs-marqeta/)
