# Getting started: accounts, Sandbox and Production, testing

From the HashNut docs (https://business.hashnut.com/docs). Generated from the docs source; don't edit by hand.

## HashNut Docs
URL: https://business.hashnut.com/docs

Accept USDT and USDC straight into wallets you control. HashNut hosts the checkout, tracks the payment on-chain and tells your server when an order is paid. It never holds your funds or your keys.

### How it works

1. **Add receiving addresses.** Paste wallet addresses you control. Buyers pay to these addresses directly.
2. **Create a payment.** Share a [payment link](https://business.hashnut.com/docs/payment-links), or have your backend create an [API order](https://business.hashnut.com/docs/api-orders) for each purchase.
3. **The buyer pays on the hosted checkout.** They pay from a browser or mobile wallet, or scan a QR code / copy the address to pay from any wallet or exchange.
4. **HashNut confirms the payment.** Once the transfer is final on the network:

   - The order becomes `paid`.
   - A signed [webhook](https://business.hashnut.com/docs/webhooks) is sent to your server.
   - The buyer sees a confirmation page or returns to your site.

### Ways to integrate

**Payment links**

No code. Create a link in the dashboard and share it by email, chat or social media.

**API orders**

Your server creates an order per purchase and sends the buyer to its hosted checkout.

**WooCommerce**

A plugin for WordPress stores priced in USD, NGN or most other currencies.

**Webhooks**

Signed notifications for order and payment events.

### Hosts

| Host | Used for |
| --- | --- |
| `https://business.hashnut.com` | Dashboard |
| `https://api.hashnut.com/lite/v1` | Merchant API (server-side only) |
| `https://pay.hashnut.com` | Hosted checkout: `/l/…` payment links, `/o/…` orders, `/r/…` receipts |

### Non-custodial by design

- Funds land in your own wallet. There is no HashNut balance to withdraw.
- Refunds are sent from your wallet; HashNut verifies and records them.
- In Production, only an owner can add or change a receiving address. Every change requires two-step confirmation and notifies all owners.

---

## Quickstart
URL: https://business.hashnut.com/docs/quickstart

Take a test payment in Sandbox in about 10 minutes. You need a wallet that can switch to a testnet (for example MetaMask, Phantom or TronLink).

1. **Add a Sandbox receiving address.**

   - Sign in at [business.hashnut.com](https://business.hashnut.com) and make sure Sandbox is selected.
   - Open **Payments → Receiving addresses** and add an address you control.
   - One EVM address works on Ethereum, Polygon and BNB Chain test networks. Tron and Solana need their own address.
   - Wait until its status is **Free**.
2. **Choose what buyers can pay with.** Open **Payments › Checkout** and enable:

   - at least one network that has a receiving address;
   - the currencies (USDT, USDC);
   - the payment methods.

   Set the order lifetime under **Settings → Payments** (5–60 minutes).
3. **Create a secret key.** Under **Developers → API keys**, create a key. Copy the `sk_test_…` value and store it on your server, for example as `HASHNUT_SECRET_KEY`. Never put it in a browser or mobile app.
4. **Create an order.**

   ```bash
   curl https://api.hashnut.com/lite/v1/orders \
     -H "Authorization: Bearer $HASHNUT_SECRET_KEY" \
     -H "Content-Type: application/json" \
     -H "Idempotency-Key: order-1001" \
     -d '{
       "amount": 25,
       "description": "Order #1001",
       "merchant_order_id": "1001",
       "redirect_url": "https://shop.example/thanks?order={ORDER_ID}"
     }'
   ```

   ```javascript
   const res = await fetch("https://api.hashnut.com/lite/v1/orders", {
     method: "POST",
     headers: {
       Authorization: `Bearer ${process.env.HASHNUT_SECRET_KEY}`,
       "Content-Type": "application/json",
       "Idempotency-Key": "order-1001",
     },
     body: JSON.stringify({
       amount: 25,
       description: "Order #1001",
       merchant_order_id: "1001",
       redirect_url: "https://shop.example/thanks?order={ORDER_ID}",
     }),
   });
   const order = await res.json();
   if (!res.ok) throw new Error(`${res.status} ${order.error.code}: ${order.error.message}`);
   // Save order.id with your purchase, then redirect the buyer to order.url
   ```

   ```php
   $ch = curl_init("https://api.hashnut.com/lite/v1/orders");
   curl_setopt_array($ch, [
     CURLOPT_POST => true,
     CURLOPT_RETURNTRANSFER => true,
     CURLOPT_HTTPHEADER => [
       "Authorization: Bearer " . getenv("HASHNUT_SECRET_KEY"),
       "Content-Type: application/json",
       "Idempotency-Key: order-1001",
     ],
     CURLOPT_POSTFIELDS => json_encode([
       "amount" => 25,
       "description" => "Order #1001",
       "merchant_order_id" => "1001",
       "redirect_url" => "https://shop.example/thanks?order={ORDER_ID}",
     ]),
   ]);
   $order = json_decode(curl_exec($ch), true);
   if (curl_getinfo($ch, CURLINFO_HTTP_CODE) >= 400) {
     throw new Exception($order["error"]["code"] . ": " . $order["error"]["message"]);
   }
   // Save $order["id"] with your purchase, then redirect the buyer to $order["url"]
   ```

   The response is `201` with an [order](https://business.hashnut.com/docs/api-orders#order-object). Save its `id` next to your own order and send the buyer to its `url`.
5. **Pay with test tokens.** Open the order `url`, pick a network and currency, and pay with your wallet or by scanning the QR code. Get free test tokens and the network's fee coin from the [faucets](https://business.hashnut.com/docs/testing).
6. **Receive the webhook.** Add your endpoint under **Developers → Webhooks** and verify the signature as shown in [Webhooks](https://business.hashnut.com/docs/webhooks). When you receive `order.paid`, fetch the order and fulfil the purchase.

### Go live

1. Switch the dashboard to Production.
2. Add and **verify** a mainnet receiving address: sign a message with that wallet, or send the exact small amount shown *from* that address (to any address).
3. Set up **Payments › Checkout** and **Settings → Payments** again; they are per environment.
4. Create an `sk_live_…` key and a Production webhook endpoint with its own signing secret.
5. Make one small real payment end to end before you announce it.

---

## Sandbox and Production
URL: https://business.hashnut.com/docs/sandbox-and-production

Two separate environments in one account: test with free test tokens, then take real payments.

### How they differ

Every account has two environments. Switch between them at the top of the dashboard.

|   | Sandbox | Production |
| --- | --- | --- |
| Networks | Testnets (Sepolia, Amoy, BSC Testnet, Nile, Solana Devnet) | Mainnets (Ethereum, Polygon, BNB Chain, Tron, Solana) |
| Money | Test tokens with no value | Real USDT / USDC |
| Secret key | `sk_test_…` | `sk_live_…` |
| Receiving addresses | Usable right away | Must be verified first |

- **Separate in each environment:** receiving addresses, orders, payment links, products, customers, API keys, webhooks, access policies and logs.
- **Shared:** your business profile, team and plan.
- **API:** the API key decides the environment. Both use the same base URL.

---

## Testing
URL: https://business.hashnut.com/docs/testing

Use Sandbox with real testnets and free test tokens. Nothing in Sandbox counts toward your plan's volume.

### Get test tokens

The buyer's wallet needs the test stablecoin **and** the network's fee coin.

| Network | Stablecoin | Fee coin |
| --- | --- | --- |
| Ethereum Sepolia | USDC: [Circle faucet](https://faucet.circle.com). USDT (Aave test token): no reliable public faucet; use USDC or another network. | ETH: [Google Cloud faucet](https://cloud.google.com/application/web3/faucet) |
| Polygon Amoy | USDC: [Circle faucet](https://faucet.circle.com) | POL: [Google Cloud faucet](https://cloud.google.com/application/web3/faucet) |
| BSC Testnet | USDT / USDC: [BNB Chain faucet](https://www.bnbchain.org/en/testnet-faucet) (check the contract matches) | tBNB: same faucet |
| Tron Nile | USDT: [Nile faucet](https://nileex.io/join/getJoinPage) | TRX: same faucet |
| Solana Devnet | USDC: [Circle faucet](https://faucet.circle.com) | SOL: [Solana faucet](https://faucet.solana.com) |

Turn on test networks in your wallet (Phantom: **Testnet Mode**). The Sandbox checkout also links to the right faucet. To test USDT, use Nile or BSC Testnet.

### Scenarios to test

| Scenario | How | Expect |
| --- | --- | --- |
| Happy path, wallet | Pay the full amount with **Pay with wallet**. | `order.created` → `order.paid`; status `paid`. |
| Happy path, QR / exchange | Choose QR / copy address and send from another wallet. | Same as above. |
| Partial payment | Send less than the amount. | `order.underpaid`, `exception: underpaid`; send the rest → `paid`. |
| Expires short | Send less, let it expire (use `expires_in: 60`). | `order.expired`, `expired_underpaid`, `payment.unmatched`. |
| Overpayment | Send more than the amount. | `order.paid` with `overpaid`; `payment.unmatched` for the extra. |
| Cancel | `POST /v1/orders/{id}/cancel` before paying. | `order.canceled`. |
| Refund | Refund from **Transactions → Refund** or record via API. | `order.refunded` and `order.refund.updated`, then `order.refund.updated` → `confirmed`. |
| Retries | Return 500 from your endpoint once. | Delivery retried; then succeeds. Check **Recent deliveries**. |
| Signature | **Send test event**; also try a wrong secret. | Valid → 2xx; wrong secret → your endpoint rejects it. |
| Idempotency | Repeat a create request with the same key and body. | `200`, same order, `Idempotent-Replayed: true`. |

### Tips

- Add a few receiving addresses per network so several buyers can pay by QR at the same time. Wallet payments aren't affected.
- **Preview** on a payment link shows checkout screens without paying; use a real Sandbox order to test the whole flow.
- Sandbox sample data in the dashboard is labelled and can be removed with **Remove sample data**.

HashNut Lite documentation · draft for review, 2026-12-06

---

## Team and roles
URL: https://business.hashnut.com/docs/team

Invite people to your business account and give each one only the access they need.

### Roles

| Role | Can do |
| --- | --- |
| **Owner** | Everything, including the team, Production receiving addresses, the plan and billing, exact-amount settings and deleting the account. |
| **Admin** | Payments, payment links, refunds, Sandbox receiving addresses, API keys and webhooks. Can't manage the team, change Production addresses or the plan. |
| **Developer** | API keys, webhooks, logs and the developer tools, plus read access. |
| **Viewer** | Read-only access to payments, balances and reports. |

### Two-step verification

Turn it on under **Settings → Profile** with an authenticator app. You get 10 recovery codes. Sensitive actions ask you to verify again if you haven't recently.

### More than one business

Open the account menu at the top left and choose **New account**. Each business account has its own addresses, payments, team and plan. How many you can own depends on your plan: Free 1, Starter 2, Growth and Pro 3.

---

## API keys and access
URL: https://business.hashnut.com/docs/api-keys

Secret keys let your server create orders and payment links. Keep them on your server, never in a browser or app.

### Secret keys

- Sandbox keys start with `sk_test_`, Production keys with `sk_live_`. Each works only in its own environment.
- Create keys under **Developers → API keys**. The full key is shown once. Owners and admins get an email every time a key is created.
- Send the key as `Authorization: Bearer sk_…` to `https://api.hashnut.com/lite/v1`.

> **Set up the payment page first.** Choose the networks and currencies for API orders under **Payments › Checkout** before you create a key. Until then the dashboard asks you to set it up, and creating a key returns `409 checkout_not_set`. Keys you already have keep working.

### Access policies

Limit where a key can be used from, under **Developers → API keys → Access policies**.

| Rule | Plans |
| --- | --- |
| Allow only certain IP addresses or ranges (CIDR) | Every plan |
| Advanced: limit by network (ASN) or country, block VPNs and proxies | Growth and Pro. Rules you already have keep working if you move to a smaller plan. |

Requests from outside a policy get `403 ip_not_allowed`. A source that keeps sending invalid keys is blocked for a while (`403 ip_blocked`); you can unblock it under **Suspicious API activity**.
