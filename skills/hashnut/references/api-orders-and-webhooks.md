# Orders from your server, webhooks and order statuses

From the HashNut docs (https://business.hashnut.com/docs). Generated from the docs source; don't edit by hand.

## API orders
URL: https://business.hashnut.com/docs/api-orders

Create one order per purchase from your backend, send the buyer to the order's hosted checkout, and reconcile with webhooks and order lookups.

| Endpoint | Description |
| --- | --- |
| `POST /v1/orders` | [Create an order](https://business.hashnut.com/docs/api-orders#create-order) |
| `GET /v1/orders/{id}` | [Retrieve an order](https://business.hashnut.com/docs/api-orders#retrieve-order) |
| `GET /v1/orders` | [List orders](https://business.hashnut.com/docs/api-orders#retrieve-order) |
| `POST /v1/orders/{id}/cancel` | [Cancel an unpaid order](https://business.hashnut.com/docs/api-orders#cancel-order) |
| `POST /v1/orders/{id}/refunds` | [Record a refund](https://business.hashnut.com/docs/refunds) |
| `GET /v1/orders/{id}/refunds` | [List an order's refunds](https://business.hashnut.com/docs/refunds) |
| `GET /v1/unmatched_payments` | [List payments to review](https://business.hashnut.com/docs/unclaimed#unmatched) |
| `GET /v1/unmatched_payments/{id}` | [Retrieve a payment to review](https://business.hashnut.com/docs/unclaimed#unmatched) |

### Authentication

Send your secret key as a Bearer token. `sk_test_…` keys act on Sandbox, `sk_live_…` keys on Production. Send request bodies as JSON.

Header:

```
Authorization: Bearer sk_test_...
```

- Create a separate key per server or integration under **Developers → API keys**. The full key is shown once.
- To rotate: create a new key, deploy it, then **Revoke** the old one. A revoked key stops working immediately.
- **Access policies** can restrict a key to IP addresses / CIDR ranges on every plan; Growth and Pro can also limit by network (ASN) and country. See [API keys and access](https://business.hashnut.com/docs/api-keys).
- Repeated requests with invalid keys from the same source are blocked temporarily (`403 ip_blocked`). Check **Suspicious API activity** in the dashboard.

> **Set up the payment page first.** Before you can create a secret key, choose which networks and currencies buyers can pay with under **Payments › Checkout** and save it. Every API order opens that page. Until it's saved, creating a key returns `409` with code `checkout_not_set`.

#### Idempotent requests

Send an `Idempotency-Key` header on `POST /v1/orders`, `POST /v1/payment_links` and `POST /v1/orders/{id}/refunds` so a retry never creates a duplicate. Use one key per logical request; your own order number works well.

- Same key, same body: you get the original object with `200` and the header `Idempotent-Replayed: true`.
- Same key, different body: `400 idempotency_error` / `idempotency_key_reused`.

#### Pagination

List endpoints return `{"object":"list","data":[…],"has_more":…}`, newest first. Pass `limit` (1–100, default 20; values outside are treated as 1 or 100).

While `has_more` is `true`, request the next page with `starting_after` set to the last `id` you received. Keep the same filters.

### Create an order

`POST /v1/orders`

Send either `amount` or `items`. Amounts are in US dollars; buyers pay the same amount in USDT or USDC (1:1). The networks, currencies and payment methods offered to the buyer come from **Payments › Checkout**.

- `amount` (number): Order total in USD, for example `25` or `19.99`. Rounded to cents; at least 0.01 and at most 100,000. Required unless you send `items`.
- `description` (string): Label for the single line item when you send `amount` (up to 100 characters).
- `items` (array): 1–20 line items with `name`, `price` (USD, 0.01–100,000 after rounding to cents) and optional `quantity` (integer 1–99). When present, items determine the total.
- `merchant_order_id` (string): Your own reference. Letters, digits, `-` and `_`, up to 64 characters. If you leave it out, HashNut fills in an ID starting with `m_`.
- `expires_in` (integer): Order lifetime in seconds, 60–3600. Default: the lifetime set in **Settings → Payments**.
- `redirect_url` (string): `http(s)` URL to send the buyer to after paying. `{ORDER_ID}` is replaced with the order ID. Overrides the default from your checkout settings. A redirect is not proof of payment: check the order from your server.
- `cancel_url` (string): `http(s)` URL for the back link at the top of the checkout, for buyers who leave without paying.
- `network` (string): Pin this order to one [network](https://business.hashnut.com/docs/networks), for example `tron-nile`. Omit to let the buyer choose from your settings.
- `asset` (string): Pin this order to `USDT` or `USDC`. Omit to let the buyer choose.
- `metadata` (object): Your own key-value data, up to 2,000 characters as JSON. Returned on the order and in webhooks. Don't store secrets or personal data here. Anything other than an object is stored as `{}`.
- `business_name` (string): Name shown on the checkout (up to 60 characters). Default: your business name.
- `reserve_address` (boolean): Default `false`: `receiving_address` is `null` until the buyer chooses how to pay. Set `true` to get a receiving address in the response; returns `409` if none is available right now.

```bash
curl https://api.hashnut.com/lite/v1/orders \
  -H "Authorization: Bearer $HASHNUT_SECRET_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: order-1002" \
  -d '{
    "items": [
      { "name": "T-shirt", "price": 18, "quantity": 2 },
      { "name": "Shipping", "price": 4 }
    ],
    "merchant_order_id": "1002",
    "metadata": { "customer_id": "c_381" }
  }'
```

```javascript
const res = await fetch("https://api.hashnut.com/lite/v1/orders", {
  method: "POST",
  headers: {
    Authorization: `Bearer ${process.env.HASHNUT_SECRET_KEY}`,
    "Content-Type": "application/json",
    "Idempotency-Key": "order-1002",
  },
  body: JSON.stringify({
    items: [
      { name: "T-shirt", price: 18, quantity: 2 },
      { name: "Shipping", price: 4 },
    ],
    merchant_order_id: "1002",
    metadata: { customer_id: "c_381" },
  }),
});
const order = await res.json();
```

```php
$ch = curl_init("https://api.hashnut.com/lite/v1/orders");
curl_setopt_array($ch, [
  CURLOPT_POST => true,
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_HTTPHEADER => [
    "Authorization: Bearer " . getenv("HASHNUT_SECRET_KEY"),
    "Content-Type: application/json",
    "Idempotency-Key: order-1002",
  ],
  CURLOPT_POSTFIELDS => json_encode([
    "items" => [
      ["name" => "T-shirt", "price" => 18, "quantity" => 2],
      ["name" => "Shipping", "price" => 4],
    ],
    "merchant_order_id" => "1002",
    "metadata" => ["customer_id" => "c_381"],
  ]),
]);
$order = json_decode(curl_exec($ch), true);
```

Returns `201` with the new [order](https://business.hashnut.com/docs/api-orders#order-object), and sends `order.created`.

### The order object

Order · paid:

```json
{
  "id": "ord_9QzK2mVt7LpA",
  "object": "order",
  "status": "paid",
  "merchant_order_id": "1002",
  "amount": 40,
  "currency": "USD",
  "asset": "USDT",
  "network": "tron-nile",
  "receiving_address": "TQ2b...k8Xw",
  "decimals": 6,
  "amount_received": 40,
  "amount_received_str": "40.00",
  "amount_received_units": "40000000",
  "amount_refunded": 0,
  "amount_refunded_str": "0.00",
  "amount_refunded_units": "0",
  "refunds": [],
  "underpaid": false,
  "transactions": [
    {
      "id": "txn_3f9a0c17d2b84e6a91c5d0e2",
      "hash": "6f1c...a09e",
      "log_index": 0,
      "amount": 40,
      "amount_str": "40.00",
      "amount_units": "40000000",
      "block": 61833012
    }
  ],
  "items": [
    { "name": "T-shirt", "price": 18, "quantity": 2 },
    { "name": "Shipping", "price": 4, "quantity": 1 }
  ],
  "url": "https://pay.hashnut.com/o/ord_9QzK2mVt7LpA",
  "redirect_url": null,
  "cancel_url": null,
  "payment_link": null,
  "metadata": { "customer_id": "c_381" },
  "custom_fields": [],
  "created": 1796529600,
  "expires_at": 1796531400,
  "paid_at": 1796530012,
  "exception": null,
  "late": false,
  "unmatched_payments": []
}
```

| Field | Description |
| --- | --- |
| `id` | HashNut order ID (`ord_…`). Store it with your purchase. |
| `status` | `open`, `confirming`, `paid`, `expired` or `canceled`. See [Order statuses](https://business.hashnut.com/docs/statuses). |
| `exception` | `null` for a normal order, otherwise what needs attention, for example `underpaid` or `overpaid`. |
| `amount`, `currency` | Order total and its currency (always `USD`). |
| `asset`, `network` | The stablecoin and network currently selected. Until the buyer pays, they may change it on the checkout. |
| `receiving_address` | Where the buyer pays. `null` until the buyer chooses how to pay (unless you used `reserve_address`). |
| `amount_received` | Stablecoin received for this order, as a JSON number (for example `40`). |
| `amount_received_str`, `amount_received_units` | The same amount, exact: a decimal string, and an integer string in the token's smallest unit. Use these to reconcile. BNB Chain tokens have 18 decimals, which a JSON number can't always hold. |
| `decimals` | Decimals of the token (6, or 18 on BNB Chain). `_units` = amount × 10decimals. |
| `underpaid` | `true` while the order is open and only part of the amount has arrived. |
| `transactions` | Incoming transfers counted toward this order. An order can be paid in several transfers. Each has `id` (never changes; use it to deduplicate), `hash`, `log_index` (position in the transaction, since one transaction can hold several transfers), `amount` with `amount_str` / `amount_units`, and `block`. |
| `refunds`, `amount_refunded` | Recorded refunds (`transaction`, `amount`, `to`, `status`, `created`) and their total, excluding invalid ones. Both amounts also come as `_str` and `_units`. |
| `late` | `true` if the order was completed by a payment that arrived after it expired. |
| `unmatched_payments` | IDs of related [payments to review](https://business.hashnut.com/docs/unclaimed#unmatched), such as an overpayment. |
| `url` | Hosted checkout for this order. Send the buyer here. |
| `redirect_url`, `cancel_url` | What you sent when creating the order, or `null`. |
| `payment_link` | ID of the payment link that created the order, or `null`. |
| `custom_fields` | Answers the buyer entered on a payment link's checkout ([custom fields](https://business.hashnut.com/docs/payment-links#custom-fields)): `key`, `label`, `type` (`text`, `numeric` or `email`) and `value` (`null` if left empty). Entered by the buyer and not verified. An empty array for orders without custom fields, including API orders. |
| `created`, `expires_at`, `paid_at` | Unix timestamps in seconds. `paid_at` is `null` until paid. |

Orders can have more fields than listed here. Ignore the ones you don't use.

### Retrieve and list orders

`GET /v1/orders/{id}`

```bash
curl https://api.hashnut.com/lite/v1/orders/ord_9QzK2mVt7LpA \
  -H "Authorization: Bearer $HASHNUT_SECRET_KEY"
```

```javascript
const res = await fetch(`https://api.hashnut.com/lite/v1/orders/${orderId}`, {
  headers: { Authorization: `Bearer ${process.env.HASHNUT_SECRET_KEY}` },
});
const order = await res.json();
```

```php
$ch = curl_init("https://api.hashnut.com/lite/v1/orders/" . urlencode($orderId));
curl_setopt_array($ch, [
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_HTTPHEADER => ["Authorization: Bearer " . getenv("HASHNUT_SECRET_KEY")],
]);
$order = json_decode(curl_exec($ch), true);
```

`GET /v1/orders?status=paid&limit=20`

Optional filters: `status` (`open`, `confirming`, `paid`, `expired`, `canceled`), `limit`, `starting_after`.

- An unknown `status` returns an empty list.
- Payment-link visits where the buyer never chose how to pay are not listed.

### Cancel an order

`POST /v1/orders/{id}/cancel`

Cancels an `open` order that has not received any funds, so the buyer can no longer pay it. Returns the order and sends `order.canceled`.

It returns `409 cannot_cancel` if funds have arrived, if the order is confirming, or if it is already finished.

```bash
curl -X POST https://api.hashnut.com/lite/v1/orders/ord_9QzK2mVt7LpA/cancel \
  -H "Authorization: Bearer $HASHNUT_SECRET_KEY"
```

```javascript
await fetch(`https://api.hashnut.com/lite/v1/orders/${orderId}/cancel`, {
  method: "POST",
  headers: { Authorization: `Bearer ${process.env.HASHNUT_SECRET_KEY}` },
});
```

```php
$ch = curl_init("https://api.hashnut.com/lite/v1/orders/" . urlencode($orderId) . "/cancel");
curl_setopt_array($ch, [
  CURLOPT_POST => true,
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_HTTPHEADER => ["Authorization: Bearer " . getenv("HASHNUT_SECRET_KEY")],
]);
$order = json_decode(curl_exec($ch), true);
```

---

## Webhooks
URL: https://business.hashnut.com/docs/webhooks

HashNut sends a signed `POST` to your endpoint when something happens to an order or a payment.

### Set up an endpoint

1. Open **Developers → Webhooks** in the environment you're working in and add your endpoint URL. It must be a public `https://` URL. Each environment can have up to 5 endpoints, for example your store plugin and n8n.
2. Copy the endpoint's **Signing secret** (`whsec_…`) to your server. Every endpoint has its own secret, and Sandbox and Production are separate.
3. Click **Send test event** to receive a `test.ping` and check your signature verification.

### Events

| Event | Sent when | `data.object` |
| --- | --- | --- |
| `order.created` | An API order is created, or a payment-link buyer chooses how to pay. | order |
| `order.underpaid` | The first part of the amount arrived. Sent once per order; check the order for later payments. | order |
| `order.paid` | The order is fully paid and final. **Fulfil here.** | order |
| `order.awaiting_review` | Time ran out while a payment that may belong to the order is waiting for your review (`status` is `awaiting_review`). Don't cancel the order yet: after you handle the payment in Unclaimed you get `order.paid` or `order.expired`. | order |
| `order.expired` | The order expired before it was paid. The buyer may still pay shortly after; you then get `order.paid` with `exception: paid_late`. Ship on `order.paid`, not on the first event you receive. | order |
| `order.canceled` | The order was canceled. | order |
| `order.refunded` | A refund was recorded on a paid order (sent together with `order.refund.updated`). | order |
| `order.refund.updated` | A refund was recorded or its status changed (`confirmed` / `invalid`). | order |
| `payment.unmatched` | A payment needs review (see [Unmatched payments](https://business.hashnut.com/docs/unclaimed#unmatched)). | unmatched_payment |
| `payment.unmatched.updated` | A payment under review was matched, refunded or dismissed, or a refund on it was confirmed or found invalid. | unmatched_payment |
| `test.ping` | You clicked **Send test event**. | `{"message": "…"}` |

Event payload:

```json
{
  "id": "evt_Lq2V7dPz9mXc",
  "object": "event",
  "type": "order.paid",
  "created": 1796530013,
  "data": {
    "object": {
      "id": "ord_9QzK2mVt7LpA",
      "object": "order",
      "status": "paid",
      "merchant_order_id": "1002",
      "amount": 40,
      "exception": null,
      ...
    }
  }
}
```

- Each request also has a `HashNut-Event-Id` header with the same event ID.
- `data.object` is a snapshot taken when the event happened.
- Every endpoint that's on gets every event, with the same event ID.

### Verify the signature

The `HashNut-Signature` header looks like `t=1796530013,v1=5257a8…`.

1. Read the **raw request body** as bytes. Don't parse and re-serialize the JSON first.
2. Compute HMAC-SHA256 of `t + "." + raw body` with your signing secret, as lowercase hex.
3. Compare it with `v1` using a constant-time comparison.
4. Reject the event if `t` is more than 5 minutes from your clock.

```javascript
import express from "express";
import { createHmac, timingSafeEqual } from "node:crypto";

const app = express();
const SECRET = process.env.HASHNUT_WEBHOOK_SECRET; // whsec_...

// Use the raw body for this route (register before any global JSON parser).
app.post("/hashnut/webhook", express.raw({ type: "application/json" }), async (req, res) => {
  if (!verifyHashNut(req.body, req.get("HashNut-Signature"), SECRET)) return res.sendStatus(400);
  const event = JSON.parse(req.body.toString("utf8"));

  // 1. Store event.id with a unique constraint; if it already exists, just return 200.
  // 2. For order events, fetch the latest order: GET /v1/orders/{event.data.object.id}
  // 3. Fulfil on status "paid" (check exception). Make fulfilment idempotent per purchase.
  res.sendStatus(200);
});

export function verifyHashNut(rawBody, header, secret, now = Date.now()) {
  if (!Buffer.isBuffer(rawBody) || typeof header !== "string" || !secret) return false;
  const parts = header.split(",").map((p) => p.trim());
  const t = parts.find((p) => /^t=\d+$/.test(p))?.slice(2);
  if (!t || Math.abs(now / 1000 - Number(t)) > 300) return false;
  const expected = createHmac("sha256", secret).update(t + ".", "utf8").update(rawBody).digest();
  return parts.some((p) =>
    /^v1=[0-9a-f]{64}$/i.test(p) && timingSafeEqual(expected, Buffer.from(p.slice(3), "hex"))
  );
}
```

```php
<?php
// Read the raw body before any framework parses it.
$raw = file_get_contents("php://input");
$secret = getenv("HASHNUT_WEBHOOK_SECRET"); // whsec_...

if (!verify_hashnut($raw, $_SERVER["HTTP_HASHNUT_SIGNATURE"] ?? "", $secret)) {
  http_response_code(400);
  exit;
}
$event = json_decode($raw, true);
// 1. Store $event["id"] with a unique constraint; if it already exists, just return 200.
// 2. For order events, fetch the latest order: GET /v1/orders/{$event["data"]["object"]["id"]}
// 3. Fulfil on status "paid" (check exception). Make fulfilment idempotent per purchase.
http_response_code(200);

function verify_hashnut(string $raw, string $header, string $secret): bool {
  $t = null; $sigs = [];
  foreach (explode(",", $header) as $part) {
    [$k, $v] = array_pad(explode("=", trim($part), 2), 2, "");
    if ($k === "t" && ctype_digit($v)) $t = $v;
    if ($k === "v1") $sigs[] = $v;
  }
  if ($t === null || abs(time() - (int) $t) > 300) return false;
  $expected = hash_hmac("sha256", $t . "." . $raw, $secret);
  foreach ($sigs as $sig) if (hash_equals($expected, $sig)) return true;
  return false;
}
```

To test from the command line, compute the same signature over a sample body and post it to your local server:

```bash
BODY='{"id":"evt_test","object":"event","type":"test.ping","created":0,"data":{"object":{"message":"hi"}}}'
T=$(date +%s)
SIG=$(printf '%s.%s' "$T" "$BODY" | openssl dgst -sha256 -hmac "$HASHNUT_WEBHOOK_SECRET" | sed 's/^.* //')
curl http://localhost:3000/hashnut/webhook \
  -H "Content-Type: application/json" \
  -H "HashNut-Signature: t=$T,v1=$SIG" \
  --data-raw "$BODY"
```

### Respond and retry

- Return any `2xx` within **10 seconds** once you have stored the event. Do slow work afterwards.
- Redirects are not followed; use the final URL.
- If the request fails or returns a non-2xx, HashNut retries after **5 s, 30 s, 2 min, 10 min and 30 min**.

  - Every attempt is signed again with the current time, so a retry still passes the five-minute check.
  - After the last retry the delivery is marked failed and you're notified, with the endpoint's URL (turn this on under **Settings → Notifications**).
- Each endpoint is delivered and retried on its own. One endpoint failing doesn't hold up the others.
- Fix the cause, then use **Resend** under **Developers → Webhooks → Recent deliveries**.

### Best practices

- **Deduplicate** on the event `id`. The same event can arrive more than once.
- **Don't rely on order.** Events are delivered independently; fetch the order for its current state.
- **Reconcile.** If your endpoint was down, list recent orders with the API to catch up.
- **Rolling an endpoint's signing secret** takes effect immediately for its new deliveries and retries. Update your server right away.

---

## Order statuses
URL: https://business.hashnut.com/docs/statuses

Use `status` to know where an order is, and `exception` to know whether it needs a human decision.

open ──► confirming ──► paid │ ├──► expired (time ran out) ├──► awaiting_review ──► paid / expired (time ran out, a payment is waiting for your review) └──► canceled (canceled by you or the shop)

| status | Meaning | What to do |
| --- | --- | --- |
| `open` | Waiting for payment. May already have a partial payment (`underpaid: true`). | Show “awaiting payment”. |
| `confirming` | The full amount was sent and is waiting for network finality. | Don't ship yet. No action needed. |
| `paid` | The full amount is final on the network. | Fulfil, after checking `exception`. |
| `expired` | Time ran out before the full amount arrived. | Release stock. Check `exception` for a partial payment. |
| `awaiting_review` | Time ran out, but a payment that may belong to this order arrived and is waiting for your review in Unclaimed (`review_payments`). | Hold the order; don't release stock. It becomes `paid` or `expired` when you handle the payment. |
| `canceled` | Canceled before any funds arrived. | None. A transfer sent afterwards appears in Unclaimed. |

### Exceptions

| exception | status | Meaning |
| --- | --- | --- |
| `null` | any | Nothing unusual. |
| `underpaid` | open / confirming | Part of the amount arrived. The checkout shows the buyer what's left; they can top up before the order expires. |
| `expired_underpaid` | expired | The order expired short. In Unclaimed you can accept it as paid or refund what arrived. |
| `overpaid` | paid | More than the amount arrived. The extra is listed in Unclaimed so you can refund it. |
| `paid_late` | paid | Completed by a payment that arrived after expiry (`late: true`). |
| `accepted_underpayment` | paid | You chose to accept a short payment as paid. |
| `matched_manually` | paid | You matched a reviewed payment to this order. |
| `partially_refunded` | paid | Some of the payment was refunded. |
| `refunded` | paid | All of the payment was refunded. |

### Common situations

| What happened | What you'll see |
| --- | --- |
| Buyer sent too little | Order stays `open` with `underpaid`; the buyer can send the rest. If it expires short: `expired_underpaid` and an Unclaimed item. |
| Buyer sent too much | Order `paid` with `overpaid`; the extra is in Unclaimed. The buyer's success page tells them they overpaid. |
| Buyer paid after expiry | A payment that arrives shortly after expiry may still complete the order (`paid_late`). Otherwise it goes to Unclaimed for you to review. |
| Buyer paid twice | The order is paid once; the second transfer is an Unclaimed item (`duplicate`). |
| Wrong currency or network | Not counted toward the order. If it's a supported stablecoin on a supported network sent to your address, it appears in Unclaimed. |
| Buyer says they paid, nothing shows | The checkout has **“Already paid but not detected?”**: the buyer pastes the transaction hash and sees whether it was found and for which order. |

> **Fulfil on `paid` only**, and look at `exception` before shipping.
> 
> - An order can still be paid after it expired: you then get `order.paid` (`exception: paid_late`) after `order.expired`. Don't treat the first event as final.
> - Use the order from `GET /v1/orders/{id}` as the source of truth, not the browser redirect.

---

## Errors
URL: https://business.hashnut.com/docs/errors

Errors use standard HTTP status codes and a JSON body. Handle them by `error.code`; `message` is for people and may change.

Error:

```json
{
  "error": {
    "type": "invalid_request_error",
    "code": "invalid_expires_in",
    "message": "expires_in must be between 60 and 3600 seconds."
  }
}
```

| HTTP | code | Meaning / what to do |
| --- | --- | --- |
| 400 | `invalid_amount` | `amount` missing, not between 0.01 and 100,000, or a refund amount ≤ 0. |
| 400 | `invalid_items` | `items` must be 1–20 entries of `{name, price 0.01–100,000, quantity 1–99}`. |
| 400 | `invalid_merchant_order_id` | Use letters, digits, `-`, `_`; max 64. |
| 400 | `invalid_redirect_url`, `invalid_cancel_url` | Must start with `http://` or `https://`. |
| 400 | `invalid_expires_in` | Must be 60–3600 seconds. |
| 400 | `invalid_network` | Unknown network, or a network from the other environment. The message lists valid values. |
| 400 | `invalid_asset` | Use `USDT` or `USDC`. |
| 400 | `asset_not_on_network` | That currency isn't available on that network (for example USDT on Solana Devnet). |
| 400 | `asset_not_in_settings` | None of the networks in your API checkout settings accepts that currency. |
| 400 | `metadata_too_large` | Keep `metadata` under 2,000 characters. |
| 400 | `invalid_starting_after` | The cursor isn't an ID from the previous page. |
| 400 | `idempotency_key_reused` | Type `idempotency_error`. The key was used with a different body; use a new key for a new request. |
| 400 | `transaction_required` | Send the refund first, then pass its hash as `transaction`. |
| 400 | `invalid_transaction` | The hash isn't in this network's format. |
| 400 | `amount_too_large` | More than the refundable amount left on the order. |
| 400 | `refund_not_verified` | The transaction doesn't send this asset from the order's receiving address to the destination. The message says why. |
| 400 | `to_required` | The payer is unknown; send `to` and `reason`. |
| 400 | `reason_required` | Refunds to an address that didn't pay need a `reason` (3+ characters). |
| 400 | `refund_failed` | Other refund problem, for example `to` isn't a valid address on this network. |
| 401 | `invalid_api_key` | Missing or wrong key. Check the environment prefix. |
| 402 | `quota_exceeded` | Type `billing_error`. Production volume for the plan is used up and new payments are paused. Upgrade or change the overage policy in billing. |
| 403 | `ip_not_allowed` | Blocked by the key's access policy. |
| 403 | `ip_blocked` | Temporarily blocked after repeated invalid keys from this source. |
| 404 | `order_not_found`, `link_not_found`, `payment_not_found` | Wrong ID, or the ID belongs to the other environment. |
| 404 | `not_found` | Unknown endpoint. Paths start with `/lite/v1/`. |
| 409 | `no_address` | No receiving address on the networks in your checkout settings (or the pinned network). |
| 409 | `address_unverified` | Production address needs verification. |
| 409 | `address_activating` | A new address isn't active yet; retry shortly. |
| 409 | `no_free_address` | All receiving addresses on that network are busy right now. Retry, add addresses, or don't use `reserve_address`. |
| 409 | `cannot_cancel` | The order has received funds or is already finished. |
| 409 | `order_not_paid` | Only paid orders can have refunds recorded. For short or late payments use Unclaimed in the dashboard. |
| 409 | `refund_already_recorded` | That transaction is already recorded as a refund. |
| 503 | `network_unavailable` | New payments on that network are paused for a moment. Retry later or use another network. |

Error `type` is one of `invalid_request_error`, `authentication_error`, `idempotency_error`, `billing_error`, `api_error`.

- Retry `5xx` responses with backoff.
- Don't retry `4xx` without changing the request.
- Send valid JSON: a body that can't be parsed is treated as empty.

> **Unexpected server errors (500)** return `{"error": "…"}`, with `error` as a plain string instead of an object. Check the type before reading `error.code`, and retry.

To debug a request, open **Developers → Logs** for its path, status and body.
