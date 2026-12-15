---
name: hashnut
description: "Integrate HashNut to accept USDT and USDC straight into the merchant's own wallets. Use when the user wants to take stablecoin or crypto payments with HashNut: creating orders or payment links with the HashNut API, receiving and verifying HashNut webhooks, or connecting WooCommerce, PrestaShop, Easy Digital Downloads, WHMCS, FOSSBilling, Paymenter, GiveWP, Paid Memberships Pro, n8n, or an Epay / Epusdt system such as Sub2API, New API, Xboard or Dujiao-Next."
---

# HashNut

HashNut is a non-custodial checkout for USDT and USDC. Buyers pay into receiving addresses the merchant controls; HashNut hosts the payment page, watches the blockchain and tells the merchant's server when an order is paid. It never holds funds or keys.

Docs: https://business.hashnut.com/docs (every page also as Markdown: add `.md`). API base URL: `https://api.hashnut.com/lite/v1/`. OpenAPI: https://business.hashnut.com/docs/openapi.yaml.

## 1. Ask which kind of integration first

| The merchant wants to… | Use | Read |
| --- | --- | --- |
| Sell without writing code | Payment links | references/payment-links.md |
| Charge from their own server or app | API orders + webhooks | references/api-orders-and-webhooks.md, references/api-reference.md |
| Add crypto to WooCommerce, PrestaShop, EDD, WHMCS, FOSSBilling, Paymenter, GiveWP, PMPro or n8n | A plugin | references/platforms.md (one section per platform) |
| Connect Sub2API, New API, Xboard, Dujiao-Next, Epusdt or another Epay (易支付) system | Epay / Epusdt compatible API | references/epay-compatible.md |
| Move from Coinbase Commerce, 188Pay or Token188 | Migration guide | references/migrate.md |

If it isn't clear, ask. Then read only the references you need.

## 2. Rules that apply to every integration

- **Sandbox first.** Sandbox uses test networks and `sk_test_…` keys; Production uses real money and `sk_live_…` keys. Each environment has its own keys, webhook secrets and data. Switch to Production only after a test order works.
- **Before keys work**, the merchant needs a receiving address on at least one network (verified, in Production) and a saved checkout setting (**Payments › Checkout** in the dashboard). Keys are in **Developers → API keys**, webhook endpoints in **Developers → Webhooks**.
- **Amounts** are US dollars; the buyer pays the same value in USDT or USDC. `amount` takes a number (`25`) or a decimal string (`"25.00"`); use a string when exactness matters.
- **An order has no receiving address until the buyer chooses how to pay** on the payment page (`url`), unless you create it with `reserve_address: true`. In Sandbox, pay it like a buyer would: open `url` and send test tokens from a testnet wallet (getting-started.md → Testing). Nothing pays automatically.
- **Webhook endpoints** must be public `https://` URLs. During local development, expose your receiver through a tunnel (for example cloudflared or ngrok), add that URL in **Developers → Webhooks**, and use **Send test event** to check your signature verification.
- **The API is the source of truth for money.** Mark an order paid only from a verified webhook or by reading the order back from the API — never from the buyer's return URL. Verify the `HashNut-Signature` header over the raw request body with the endpoint's signing secret, and handle each event once.
- Use an `Idempotency-Key` when creating orders, so a retry doesn't create a second order.
- **Refunds** go out from the merchant's own wallet; then record them in HashNut (dashboard **Transactions → Refund**, or `POST /v1/orders/{id}/refunds`). A platform's own refund button doesn't move crypto.
- Never ask for or print a merchant's real secret key or seed phrase. Read keys from environment variables in code.
- Don't invent fields, events or menu names: look them up in the references. Keep dashboard menu names in English; answer in the user's language.

## 3. References

- references/getting-started.md — Getting started: accounts, Sandbox and Production, testing. Read when setting up an account, choosing Sandbox or Production, test tokens, team roles and API keys.
- references/payment-links.md — Payment links (no code). Read when the merchant wants to sell without writing code.
- references/api-orders-and-webhooks.md — Orders from your server, webhooks and order statuses. Read when creating orders with the API, handling webhooks and verifying signatures, order statuses, errors.
- references/api-reference.md — API reference with code samples. Read when looking up an endpoint, its parameters, or sample code in curl / Node.js / Python / PHP / Go.
- references/platforms.md — Plugins and platforms. Read when connecting WooCommerce, PrestaShop, Easy Digital Downloads, WHMCS, FOSSBilling, Paymenter, GiveWP, Paid Memberships Pro or n8n.
- references/epay-compatible.md — Epay / Epusdt compatible API. Read when connecting Sub2API, New API, Xboard, Dujiao-Next, Epusdt or another Epay (易支付) system, including amounts in USD or CNY.
- references/networks-and-amounts.md — Networks, currencies and exact amounts. Read when which networks and tokens are supported, contract addresses, how amounts and exact amounts work.
- references/refunds-and-exceptions.md — Unclaimed payments, refunds and receipts. Read when underpaid, overpaid, late or unmatched payments, refunds, receipts.
- references/migrate.md — Moving from Coinbase Commerce, 188Pay or Token188. Read when switching from another crypto gateway.
- references/billing.md — HashNut plans and billing. Read when what HashNut costs the merchant.
