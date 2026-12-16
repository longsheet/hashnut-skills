# API reference with code samples

From the HashNut docs (https://business.hashnut.com/docs). Generated from the docs source; don't edit by hand.

## API reference
URL: https://business.hashnut.com/docs/api-reference

Every endpoint of the HashNut API with examples in curl, Node.js, Python and PHP, plus webhook signature checks. The full machine-readable description is in [openapi.yaml](https://business.hashnut.com/docs/openapi.yaml).

### Basics

- **Base URL:** `https://api.hashnut.com/lite`. All paths start with `/v1/`.
- **Authentication:** `Authorization: Bearer sk_test_…` (Sandbox) or `sk_live_…` (Production). The key decides the environment. Keep keys on your server.
- **Amounts** are in US dollars. Amounts received are also given as exact strings (`_str`) and smallest units (`_units`).
- **Idempotency:** send `Idempotency-Key` on create calls. A retry with the same key and body returns the original (header `Idempotent-Replayed: true`). The same key with a different body returns 400 `idempotency_key_reused`.
- **Errors:** `{ "error": { "type", "code", "message" } }` with an HTTP status. An unexpected server error (500) has `error` as a plain string. See [Errors](https://business.hashnut.com/docs/errors).
- **OpenAPI:** [Download openapi.yaml](https://business.hashnut.com/docs/openapi.yaml) (OpenAPI 3.1) for code generators and API tools.

Set your key in the environment before running the examples: `export HASHNUT_SECRET_KEY=sk_test_…`. The Python examples use `requests` (`pip install requests`).

### Orders

#### Create an order

`POST /v1/orders`

Creates an order for an amount in US dollars. Send the buyer to `url`. Use an `Idempotency-Key` so a retry returns the same order.

Optional: `description`, `merchant_order_id`, `metadata`, `redirect_url`, `cancel_url`, `expires_in` (60–3600 seconds), `network`, `asset`, `reserve_address` (take a receiving address now instead of when the buyer picks how to pay).

```bash
curl -X POST "https://api.hashnut.com/lite/v1/orders" \
  -H "Authorization: Bearer $HASHNUT_SECRET_KEY" \
  -H "Idempotency-Key: order-1001" \
  -H "Content-Type: application/json" \
  -d '{"amount":25,"description":"Order #1001","merchant_order_id":"1001","metadata":{"customer":"42"}}'
```

```javascript
const res = await fetch("https://api.hashnut.com/lite/v1/orders", {
  method: "POST",
  headers: {
    Authorization: `Bearer ${process.env.HASHNUT_SECRET_KEY}`,
    "Content-Type": "application/json",
    "Idempotency-Key": "order-1001",
  },
  body: JSON.stringify({"amount":25,"description":"Order #1001","merchant_order_id":"1001","metadata":{"customer":"42"}}),
});
const data = await res.json();
if (!res.ok) throw new Error(`${res.status} ${JSON.stringify(data.error)}`); // error is { type, code, message }, or a string on a 500
console.log(JSON.stringify(data, null, 2));
```

```python
import os, json, requests

res = requests.post(
    "https://api.hashnut.com/lite/v1/orders",
    headers={"Authorization": "Bearer " + os.environ["HASHNUT_SECRET_KEY"], "Idempotency-Key": "order-1001"},
    json={"amount": 25, "description": "Order #1001", "merchant_order_id": "1001", "metadata": {"customer": "42"}},
    timeout=30,
)
data = res.json()
if not res.ok:
    raise RuntimeError(f"{res.status_code} {data['error']}")  # {type, code, message}, or a string on a 500
print(json.dumps(data, indent=2))
```

```php
<?php
$ch = curl_init("https://api.hashnut.com/lite/v1/orders");
curl_setopt_array($ch, [
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_CUSTOMREQUEST => "POST",
  CURLOPT_HTTPHEADER => [
    "Authorization: Bearer " . getenv("HASHNUT_SECRET_KEY"),
    "Content-Type: application/json",
    "Idempotency-Key: order-1001",
  ],
  CURLOPT_POSTFIELDS => json_encode(["amount" => 25, "description" => "Order #1001", "merchant_order_id" => "1001", "metadata" => ["customer" => "42"]]),
]);
$data = json_decode(curl_exec($ch), true);
$status = curl_getinfo($ch, CURLINFO_HTTP_CODE);
if ($status >= 400) {
  throw new RuntimeException("$status " . json_encode($data['error'] ?? null)); // {type, code, message}, or a string on a 500
}
echo json_encode($data, JSON_PRETTY_PRINT);
```

Returns: An **order** object.

#### Get an order

`GET /v1/orders/{id}`

Returns the order with its status, amounts received and refunded, and every on-chain transaction.

```bash
curl "https://api.hashnut.com/lite/v1/orders/ord_8b1f0c2a7d9e" \
  -H "Authorization: Bearer $HASHNUT_SECRET_KEY"
```

```javascript
const res = await fetch("https://api.hashnut.com/lite/v1/orders/ord_8b1f0c2a7d9e", {
  headers: {
    Authorization: `Bearer ${process.env.HASHNUT_SECRET_KEY}`,
  },
});
const data = await res.json();
if (!res.ok) throw new Error(`${res.status} ${JSON.stringify(data.error)}`); // error is { type, code, message }, or a string on a 500
console.log(JSON.stringify(data, null, 2));
```

```python
import os, json, requests

res = requests.get(
    "https://api.hashnut.com/lite/v1/orders/ord_8b1f0c2a7d9e",
    headers={"Authorization": "Bearer " + os.environ["HASHNUT_SECRET_KEY"]},
    timeout=30,
)
data = res.json()
if not res.ok:
    raise RuntimeError(f"{res.status_code} {data['error']}")  # {type, code, message}, or a string on a 500
print(json.dumps(data, indent=2))
```

```php
<?php
$ch = curl_init("https://api.hashnut.com/lite/v1/orders/ord_8b1f0c2a7d9e");
curl_setopt_array($ch, [
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_HTTPHEADER => [
    "Authorization: Bearer " . getenv("HASHNUT_SECRET_KEY"),
  ],
]);
$data = json_decode(curl_exec($ch), true);
$status = curl_getinfo($ch, CURLINFO_HTTP_CODE);
if ($status >= 400) {
  throw new RuntimeException("$status " . json_encode($data['error'] ?? null)); // {type, code, message}, or a string on a 500
}
echo json_encode($data, JSON_PRETTY_PRINT);
```

Returns: An **order** object.

#### List orders

`GET /v1/orders`

Newest first. `limit` 1–100 (default 20), `status` (open, confirming, paid, expired, canceled), and `starting_after` with the last ID of the previous page.

```bash
curl "https://api.hashnut.com/lite/v1/orders?limit=10&status=paid" \
  -H "Authorization: Bearer $HASHNUT_SECRET_KEY"
```

```javascript
const res = await fetch("https://api.hashnut.com/lite/v1/orders?limit=10&status=paid", {
  headers: {
    Authorization: `Bearer ${process.env.HASHNUT_SECRET_KEY}`,
  },
});
const data = await res.json();
if (!res.ok) throw new Error(`${res.status} ${JSON.stringify(data.error)}`); // error is { type, code, message }, or a string on a 500
console.log(JSON.stringify(data, null, 2));
```

```python
import os, json, requests

res = requests.get(
    "https://api.hashnut.com/lite/v1/orders?limit=10&status=paid",
    headers={"Authorization": "Bearer " + os.environ["HASHNUT_SECRET_KEY"]},
    timeout=30,
)
data = res.json()
if not res.ok:
    raise RuntimeError(f"{res.status_code} {data['error']}")  # {type, code, message}, or a string on a 500
print(json.dumps(data, indent=2))
```

```php
<?php
$ch = curl_init("https://api.hashnut.com/lite/v1/orders?limit=10&status=paid");
curl_setopt_array($ch, [
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_HTTPHEADER => [
    "Authorization: Bearer " . getenv("HASHNUT_SECRET_KEY"),
  ],
]);
$data = json_decode(curl_exec($ch), true);
$status = curl_getinfo($ch, CURLINFO_HTTP_CODE);
if ($status >= 400) {
  throw new RuntimeException("$status " . json_encode($data['error'] ?? null)); // {type, code, message}, or a string on a 500
}
echo json_encode($data, JSON_PRETTY_PRINT);
```

Returns: A list: `{ "object": "list", "data": [...], "has_more": false }`.

#### Cancel an order

`POST /v1/orders/{id}/cancel`

Cancels an open order that hasn't received any money and frees its address. Returns 409 `cannot_cancel` otherwise.

```bash
curl -X POST "https://api.hashnut.com/lite/v1/orders/ord_8b1f0c2a7d9e/cancel" \
  -H "Authorization: Bearer $HASHNUT_SECRET_KEY"
```

```javascript
const res = await fetch("https://api.hashnut.com/lite/v1/orders/ord_8b1f0c2a7d9e/cancel", {
  method: "POST",
  headers: {
    Authorization: `Bearer ${process.env.HASHNUT_SECRET_KEY}`,
  },
});
const data = await res.json();
if (!res.ok) throw new Error(`${res.status} ${JSON.stringify(data.error)}`); // error is { type, code, message }, or a string on a 500
console.log(JSON.stringify(data, null, 2));
```

```python
import os, json, requests

res = requests.post(
    "https://api.hashnut.com/lite/v1/orders/ord_8b1f0c2a7d9e/cancel",
    headers={"Authorization": "Bearer " + os.environ["HASHNUT_SECRET_KEY"]},
    timeout=30,
)
data = res.json()
if not res.ok:
    raise RuntimeError(f"{res.status_code} {data['error']}")  # {type, code, message}, or a string on a 500
print(json.dumps(data, indent=2))
```

```php
<?php
$ch = curl_init("https://api.hashnut.com/lite/v1/orders/ord_8b1f0c2a7d9e/cancel");
curl_setopt_array($ch, [
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_CUSTOMREQUEST => "POST",
  CURLOPT_HTTPHEADER => [
    "Authorization: Bearer " . getenv("HASHNUT_SECRET_KEY"),
  ],
  CURLOPT_POSTFIELDS => "{}",
]);
$data = json_decode(curl_exec($ch), true);
$status = curl_getinfo($ch, CURLINFO_HTTP_CODE);
if ($status >= 400) {
  throw new RuntimeException("$status " . json_encode($data['error'] ?? null)); // {type, code, message}, or a string on a 500
}
echo json_encode($data, JSON_PRETTY_PRINT);
```

Returns: An **order** object.

### Refunds

#### Record a refund

`POST /v1/orders/{id}/refunds`

HashNut never holds your money. Send the refund from your own wallet first, then pass its transaction hash and the `amount` you sent (a number, or a string such as `"5.00"` for exact values).

HashNut checks the transaction on-chain before recording it.

Optional: `to`, `reason`.

```bash
curl -X POST "https://api.hashnut.com/lite/v1/orders/ord_8b1f0c2a7d9e/refunds" \
  -H "Authorization: Bearer $HASHNUT_SECRET_KEY" \
  -H "Content-Type: application/json" \
  -d '{"transaction":"0xYOUR_REFUND_TX_HASH","amount":"5.00","reason":"Customer returned the item"}'
```

```javascript
const res = await fetch("https://api.hashnut.com/lite/v1/orders/ord_8b1f0c2a7d9e/refunds", {
  method: "POST",
  headers: {
    Authorization: `Bearer ${process.env.HASHNUT_SECRET_KEY}`,
    "Content-Type": "application/json",
  },
  body: JSON.stringify({"transaction":"0xYOUR_REFUND_TX_HASH","amount":"5.00","reason":"Customer returned the item"}),
});
const data = await res.json();
if (!res.ok) throw new Error(`${res.status} ${JSON.stringify(data.error)}`); // error is { type, code, message }, or a string on a 500
console.log(JSON.stringify(data, null, 2));
```

```python
import os, json, requests

res = requests.post(
    "https://api.hashnut.com/lite/v1/orders/ord_8b1f0c2a7d9e/refunds",
    headers={"Authorization": "Bearer " + os.environ["HASHNUT_SECRET_KEY"]},
    json={"transaction": "0xYOUR_REFUND_TX_HASH", "amount": "5.00", "reason": "Customer returned the item"},
    timeout=30,
)
data = res.json()
if not res.ok:
    raise RuntimeError(f"{res.status_code} {data['error']}")  # {type, code, message}, or a string on a 500
print(json.dumps(data, indent=2))
```

```php
<?php
$ch = curl_init("https://api.hashnut.com/lite/v1/orders/ord_8b1f0c2a7d9e/refunds");
curl_setopt_array($ch, [
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_CUSTOMREQUEST => "POST",
  CURLOPT_HTTPHEADER => [
    "Authorization: Bearer " . getenv("HASHNUT_SECRET_KEY"),
    "Content-Type: application/json",
  ],
  CURLOPT_POSTFIELDS => json_encode(["transaction" => "0xYOUR_REFUND_TX_HASH", "amount" => "5.00", "reason" => "Customer returned the item"]),
]);
$data = json_decode(curl_exec($ch), true);
$status = curl_getinfo($ch, CURLINFO_HTTP_CODE);
if ($status >= 400) {
  throw new RuntimeException("$status " . json_encode($data['error'] ?? null)); // {type, code, message}, or a string on a 500
}
echo json_encode($data, JSON_PRETTY_PRINT);
```

Returns: A **refund** object (201 Created).

#### List an order's refunds

`GET /v1/orders/{id}/refunds`

Every refund recorded for the order.

```bash
curl "https://api.hashnut.com/lite/v1/orders/ord_8b1f0c2a7d9e/refunds" \
  -H "Authorization: Bearer $HASHNUT_SECRET_KEY"
```

```javascript
const res = await fetch("https://api.hashnut.com/lite/v1/orders/ord_8b1f0c2a7d9e/refunds", {
  headers: {
    Authorization: `Bearer ${process.env.HASHNUT_SECRET_KEY}`,
  },
});
const data = await res.json();
if (!res.ok) throw new Error(`${res.status} ${JSON.stringify(data.error)}`); // error is { type, code, message }, or a string on a 500
console.log(JSON.stringify(data, null, 2));
```

```python
import os, json, requests

res = requests.get(
    "https://api.hashnut.com/lite/v1/orders/ord_8b1f0c2a7d9e/refunds",
    headers={"Authorization": "Bearer " + os.environ["HASHNUT_SECRET_KEY"]},
    timeout=30,
)
data = res.json()
if not res.ok:
    raise RuntimeError(f"{res.status_code} {data['error']}")  # {type, code, message}, or a string on a 500
print(json.dumps(data, indent=2))
```

```php
<?php
$ch = curl_init("https://api.hashnut.com/lite/v1/orders/ord_8b1f0c2a7d9e/refunds");
curl_setopt_array($ch, [
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_HTTPHEADER => [
    "Authorization: Bearer " . getenv("HASHNUT_SECRET_KEY"),
  ],
]);
$data = json_decode(curl_exec($ch), true);
$status = curl_getinfo($ch, CURLINFO_HTTP_CODE);
if ($status >= 400) {
  throw new RuntimeException("$status " . json_encode($data['error'] ?? null)); // {type, code, message}, or a string on a 500
}
echo json_encode($data, JSON_PRETTY_PRINT);
```

Returns: A list: `{ "object": "list", "data": [...], "has_more": false }`.

### Unmatched payments

#### List unmatched payments

`GET /v1/unmatched_payments`

Money that arrived but no open order could claim: late, extra, duplicate or unknown payments. Filter with `status` and `kind`; page with `limit` and `starting_after`.

```bash
curl "https://api.hashnut.com/lite/v1/unmatched_payments?limit=10" \
  -H "Authorization: Bearer $HASHNUT_SECRET_KEY"
```

```javascript
const res = await fetch("https://api.hashnut.com/lite/v1/unmatched_payments?limit=10", {
  headers: {
    Authorization: `Bearer ${process.env.HASHNUT_SECRET_KEY}`,
  },
});
const data = await res.json();
if (!res.ok) throw new Error(`${res.status} ${JSON.stringify(data.error)}`); // error is { type, code, message }, or a string on a 500
console.log(JSON.stringify(data, null, 2));
```

```python
import os, json, requests

res = requests.get(
    "https://api.hashnut.com/lite/v1/unmatched_payments?limit=10",
    headers={"Authorization": "Bearer " + os.environ["HASHNUT_SECRET_KEY"]},
    timeout=30,
)
data = res.json()
if not res.ok:
    raise RuntimeError(f"{res.status_code} {data['error']}")  # {type, code, message}, or a string on a 500
print(json.dumps(data, indent=2))
```

```php
<?php
$ch = curl_init("https://api.hashnut.com/lite/v1/unmatched_payments?limit=10");
curl_setopt_array($ch, [
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_HTTPHEADER => [
    "Authorization: Bearer " . getenv("HASHNUT_SECRET_KEY"),
  ],
]);
$data = json_decode(curl_exec($ch), true);
$status = curl_getinfo($ch, CURLINFO_HTTP_CODE);
if ($status >= 400) {
  throw new RuntimeException("$status " . json_encode($data['error'] ?? null)); // {type, code, message}, or a string on a 500
}
echo json_encode($data, JSON_PRETTY_PRINT);
```

Returns: A list: `{ "object": "list", "data": [...], "has_more": false }`.

#### Get an unmatched payment

`GET /v1/unmatched_payments/{id}`

One unmatched payment.

```bash
curl "https://api.hashnut.com/lite/v1/unmatched_payments/unc_4k2m9p7q1w3e" \
  -H "Authorization: Bearer $HASHNUT_SECRET_KEY"
```

```javascript
const res = await fetch("https://api.hashnut.com/lite/v1/unmatched_payments/unc_4k2m9p7q1w3e", {
  headers: {
    Authorization: `Bearer ${process.env.HASHNUT_SECRET_KEY}`,
  },
});
const data = await res.json();
if (!res.ok) throw new Error(`${res.status} ${JSON.stringify(data.error)}`); // error is { type, code, message }, or a string on a 500
console.log(JSON.stringify(data, null, 2));
```

```python
import os, json, requests

res = requests.get(
    "https://api.hashnut.com/lite/v1/unmatched_payments/unc_4k2m9p7q1w3e",
    headers={"Authorization": "Bearer " + os.environ["HASHNUT_SECRET_KEY"]},
    timeout=30,
)
data = res.json()
if not res.ok:
    raise RuntimeError(f"{res.status_code} {data['error']}")  # {type, code, message}, or a string on a 500
print(json.dumps(data, indent=2))
```

```php
<?php
$ch = curl_init("https://api.hashnut.com/lite/v1/unmatched_payments/unc_4k2m9p7q1w3e");
curl_setopt_array($ch, [
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_HTTPHEADER => [
    "Authorization: Bearer " . getenv("HASHNUT_SECRET_KEY"),
  ],
]);
$data = json_decode(curl_exec($ch), true);
$status = curl_getinfo($ch, CURLINFO_HTTP_CODE);
if ($status >= 400) {
  throw new RuntimeException("$status " . json_encode($data['error'] ?? null)); // {type, code, message}, or a string on a 500
}
echo json_encode($data, JSON_PRETTY_PRINT);
```

Returns: An **unmatched payment** object.

### Payment links

#### Create a payment link

`POST /v1/payment_links`

A reusable link anyone can pay. `items` is 1–20 entries of name, price (USD) and quantity. Optional: `business_name`, `networks`, `assets`, `redirect_url`, `cancel_url`.

```bash
curl -X POST "https://api.hashnut.com/lite/v1/payment_links" \
  -H "Authorization: Bearer $HASHNUT_SECRET_KEY" \
  -H "Content-Type: application/json" \
  -d '{"items":[{"name":"Ebook","price":9,"quantity":1}],"business_name":"Acme Studio"}'
```

```javascript
const res = await fetch("https://api.hashnut.com/lite/v1/payment_links", {
  method: "POST",
  headers: {
    Authorization: `Bearer ${process.env.HASHNUT_SECRET_KEY}`,
    "Content-Type": "application/json",
  },
  body: JSON.stringify({"items":[{"name":"Ebook","price":9,"quantity":1}],"business_name":"Acme Studio"}),
});
const data = await res.json();
if (!res.ok) throw new Error(`${res.status} ${JSON.stringify(data.error)}`); // error is { type, code, message }, or a string on a 500
console.log(JSON.stringify(data, null, 2));
```

```python
import os, json, requests

res = requests.post(
    "https://api.hashnut.com/lite/v1/payment_links",
    headers={"Authorization": "Bearer " + os.environ["HASHNUT_SECRET_KEY"]},
    json={"items": [{"name": "Ebook", "price": 9, "quantity": 1}], "business_name": "Acme Studio"},
    timeout=30,
)
data = res.json()
if not res.ok:
    raise RuntimeError(f"{res.status_code} {data['error']}")  # {type, code, message}, or a string on a 500
print(json.dumps(data, indent=2))
```

```php
<?php
$ch = curl_init("https://api.hashnut.com/lite/v1/payment_links");
curl_setopt_array($ch, [
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_CUSTOMREQUEST => "POST",
  CURLOPT_HTTPHEADER => [
    "Authorization: Bearer " . getenv("HASHNUT_SECRET_KEY"),
    "Content-Type: application/json",
  ],
  CURLOPT_POSTFIELDS => json_encode(["items" => [["name" => "Ebook", "price" => 9, "quantity" => 1]], "business_name" => "Acme Studio"]),
]);
$data = json_decode(curl_exec($ch), true);
$status = curl_getinfo($ch, CURLINFO_HTTP_CODE);
if ($status >= 400) {
  throw new RuntimeException("$status " . json_encode($data['error'] ?? null)); // {type, code, message}, or a string on a 500
}
echo json_encode($data, JSON_PRETTY_PRINT);
```

Returns: A **payment link** object with its `url`.

#### List payment links

`GET /v1/payment_links`

All payment links in this environment.

```bash
curl "https://api.hashnut.com/lite/v1/payment_links" \
  -H "Authorization: Bearer $HASHNUT_SECRET_KEY"
```

```javascript
const res = await fetch("https://api.hashnut.com/lite/v1/payment_links", {
  headers: {
    Authorization: `Bearer ${process.env.HASHNUT_SECRET_KEY}`,
  },
});
const data = await res.json();
if (!res.ok) throw new Error(`${res.status} ${JSON.stringify(data.error)}`); // error is { type, code, message }, or a string on a 500
console.log(JSON.stringify(data, null, 2));
```

```python
import os, json, requests

res = requests.get(
    "https://api.hashnut.com/lite/v1/payment_links",
    headers={"Authorization": "Bearer " + os.environ["HASHNUT_SECRET_KEY"]},
    timeout=30,
)
data = res.json()
if not res.ok:
    raise RuntimeError(f"{res.status_code} {data['error']}")  # {type, code, message}, or a string on a 500
print(json.dumps(data, indent=2))
```

```php
<?php
$ch = curl_init("https://api.hashnut.com/lite/v1/payment_links");
curl_setopt_array($ch, [
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_HTTPHEADER => [
    "Authorization: Bearer " . getenv("HASHNUT_SECRET_KEY"),
  ],
]);
$data = json_decode(curl_exec($ch), true);
$status = curl_getinfo($ch, CURLINFO_HTTP_CODE);
if ($status >= 400) {
  throw new RuntimeException("$status " . json_encode($data['error'] ?? null)); // {type, code, message}, or a string on a 500
}
echo json_encode($data, JSON_PRETTY_PRINT);
```

Returns: A list: `{ "object": "list", "data": [...], "has_more": false }`.

#### Get a payment link

`GET /v1/payment_links/{id}`

One payment link.

```bash
curl "https://api.hashnut.com/lite/v1/payment_links/plink_7c3d9a1e5f2b" \
  -H "Authorization: Bearer $HASHNUT_SECRET_KEY"
```

```javascript
const res = await fetch("https://api.hashnut.com/lite/v1/payment_links/plink_7c3d9a1e5f2b", {
  headers: {
    Authorization: `Bearer ${process.env.HASHNUT_SECRET_KEY}`,
  },
});
const data = await res.json();
if (!res.ok) throw new Error(`${res.status} ${JSON.stringify(data.error)}`); // error is { type, code, message }, or a string on a 500
console.log(JSON.stringify(data, null, 2));
```

```python
import os, json, requests

res = requests.get(
    "https://api.hashnut.com/lite/v1/payment_links/plink_7c3d9a1e5f2b",
    headers={"Authorization": "Bearer " + os.environ["HASHNUT_SECRET_KEY"]},
    timeout=30,
)
data = res.json()
if not res.ok:
    raise RuntimeError(f"{res.status_code} {data['error']}")  # {type, code, message}, or a string on a 500
print(json.dumps(data, indent=2))
```

```php
<?php
$ch = curl_init("https://api.hashnut.com/lite/v1/payment_links/plink_7c3d9a1e5f2b");
curl_setopt_array($ch, [
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_HTTPHEADER => [
    "Authorization: Bearer " . getenv("HASHNUT_SECRET_KEY"),
  ],
]);
$data = json_decode(curl_exec($ch), true);
$status = curl_getinfo($ch, CURLINFO_HTTP_CODE);
if ($status >= 400) {
  throw new RuntimeException("$status " . json_encode($data['error'] ?? null)); // {type, code, message}, or a string on a 500
}
echo json_encode($data, JSON_PRETTY_PRINT);
```

Returns: A **payment link** object with its `url`.

#### Turn a payment link off or on

`POST /v1/payment_links/{id}`

Send `active: false` to stop accepting payments on the link, `true` to turn it back on.

```bash
curl -X POST "https://api.hashnut.com/lite/v1/payment_links/plink_7c3d9a1e5f2b" \
  -H "Authorization: Bearer $HASHNUT_SECRET_KEY" \
  -H "Content-Type: application/json" \
  -d '{"active":false}'
```

```javascript
const res = await fetch("https://api.hashnut.com/lite/v1/payment_links/plink_7c3d9a1e5f2b", {
  method: "POST",
  headers: {
    Authorization: `Bearer ${process.env.HASHNUT_SECRET_KEY}`,
    "Content-Type": "application/json",
  },
  body: JSON.stringify({"active":false}),
});
const data = await res.json();
if (!res.ok) throw new Error(`${res.status} ${JSON.stringify(data.error)}`); // error is { type, code, message }, or a string on a 500
console.log(JSON.stringify(data, null, 2));
```

```python
import os, json, requests

res = requests.post(
    "https://api.hashnut.com/lite/v1/payment_links/plink_7c3d9a1e5f2b",
    headers={"Authorization": "Bearer " + os.environ["HASHNUT_SECRET_KEY"]},
    json={"active": False},
    timeout=30,
)
data = res.json()
if not res.ok:
    raise RuntimeError(f"{res.status_code} {data['error']}")  # {type, code, message}, or a string on a 500
print(json.dumps(data, indent=2))
```

```php
<?php
$ch = curl_init("https://api.hashnut.com/lite/v1/payment_links/plink_7c3d9a1e5f2b");
curl_setopt_array($ch, [
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_CUSTOMREQUEST => "POST",
  CURLOPT_HTTPHEADER => [
    "Authorization: Bearer " . getenv("HASHNUT_SECRET_KEY"),
    "Content-Type: application/json",
  ],
  CURLOPT_POSTFIELDS => json_encode(["active" => false]),
]);
$data = json_decode(curl_exec($ch), true);
$status = curl_getinfo($ch, CURLINFO_HTTP_CODE);
if ($status >= 400) {
  throw new RuntimeException("$status " . json_encode($data['error'] ?? null)); // {type, code, message}, or a string on a 500
}
echo json_encode($data, JSON_PRETTY_PRINT);
```

Returns: A **payment link** object with its `url`.

### Exchange rate

#### Get the USDT / NGN rate

`GET /v1/rates/usdt-ngn`

The Nigerian naira rate HashNut uses to convert NGN prices (the WooCommerce plugin uses it). Public: no key needed. When no source is available, `rate` is null and `status` is `unavailable`.

```bash
curl "https://api.hashnut.com/lite/v1/rates/usdt-ngn" \
  -H "Authorization: Bearer $HASHNUT_SECRET_KEY"
```

```javascript
const res = await fetch("https://api.hashnut.com/lite/v1/rates/usdt-ngn", {
  headers: {
    Authorization: `Bearer ${process.env.HASHNUT_SECRET_KEY}`,
  },
});
const data = await res.json();
if (!res.ok) throw new Error(`${res.status} ${JSON.stringify(data.error)}`); // error is { type, code, message }, or a string on a 500
console.log(JSON.stringify(data, null, 2));
```

```python
import os, json, requests

res = requests.get(
    "https://api.hashnut.com/lite/v1/rates/usdt-ngn",
    headers={"Authorization": "Bearer " + os.environ["HASHNUT_SECRET_KEY"]},
    timeout=30,
)
data = res.json()
if not res.ok:
    raise RuntimeError(f"{res.status_code} {data['error']}")  # {type, code, message}, or a string on a 500
print(json.dumps(data, indent=2))
```

```php
<?php
$ch = curl_init("https://api.hashnut.com/lite/v1/rates/usdt-ngn");
curl_setopt_array($ch, [
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_HTTPHEADER => [
    "Authorization: Bearer " . getenv("HASHNUT_SECRET_KEY"),
  ],
]);
$data = json_decode(curl_exec($ch), true);
$status = curl_getinfo($ch, CURLINFO_HTTP_CODE);
if ($status >= 400) {
  throw new RuntimeException("$status " . json_encode($data['error'] ?? null)); // {type, code, message}, or a string on a 500
}
echo json_encode($data, JSON_PRETTY_PRINT);
```

Returns: A rate object: `rate` (store currency per USDT), `status`, `source` and when it was fetched.

#### List the store currencies HashNut has a rate for

`GET /v1/rates/currencies`

USD (1:1), NGN, and every national currency at least two of Wise, CoinGecko and Coinbase quote, with how many sources quote it. Currencies HashNut doesn't support at all are listed in `not_supported`. Public: no key needed.

```bash
curl "https://api.hashnut.com/lite/v1/rates/currencies" \
  -H "Authorization: Bearer $HASHNUT_SECRET_KEY"
```

```javascript
const res = await fetch("https://api.hashnut.com/lite/v1/rates/currencies", {
  headers: {
    Authorization: `Bearer ${process.env.HASHNUT_SECRET_KEY}`,
  },
});
const data = await res.json();
if (!res.ok) throw new Error(`${res.status} ${JSON.stringify(data.error)}`); // error is { type, code, message }, or a string on a 500
console.log(JSON.stringify(data, null, 2));
```

```python
import os, json, requests

res = requests.get(
    "https://api.hashnut.com/lite/v1/rates/currencies",
    headers={"Authorization": "Bearer " + os.environ["HASHNUT_SECRET_KEY"]},
    timeout=30,
)
data = res.json()
if not res.ok:
    raise RuntimeError(f"{res.status_code} {data['error']}")  # {type, code, message}, or a string on a 500
print(json.dumps(data, indent=2))
```

```php
<?php
$ch = curl_init("https://api.hashnut.com/lite/v1/rates/currencies");
curl_setopt_array($ch, [
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_HTTPHEADER => [
    "Authorization: Bearer " . getenv("HASHNUT_SECRET_KEY"),
  ],
]);
$data = json_decode(curl_exec($ch), true);
$status = curl_getinfo($ch, CURLINFO_HTTP_CODE);
if ($status >= 400) {
  throw new RuntimeException("$status " . json_encode($data['error'] ?? null)); // {type, code, message}, or a string on a 500
}
echo json_encode($data, JSON_PRETTY_PRINT);
```

Returns: A list: `{ "object": "list", "data": [...], "has_more": false }`.

#### Get the USDT rate for a store currency

`GET /v1/rates/usdt-{currency}`

Same shape as USDT / NGN, for any currency in the list (lowercase code, e.g. `usdt-eur`).

- `rate` is store currency per 1 USD. When there is no reliable rate it is null and `status` is `unavailable`.
- A currency HashNut has no rate for answers 404 `unsupported_currency`.
- One it doesn't support answers 404 `currency_not_supported`.
- Public: no key needed.

```bash
curl "https://api.hashnut.com/lite/v1/rates/usdt-eur" \
  -H "Authorization: Bearer $HASHNUT_SECRET_KEY"
```

```javascript
const res = await fetch("https://api.hashnut.com/lite/v1/rates/usdt-eur", {
  headers: {
    Authorization: `Bearer ${process.env.HASHNUT_SECRET_KEY}`,
  },
});
const data = await res.json();
if (!res.ok) throw new Error(`${res.status} ${JSON.stringify(data.error)}`); // error is { type, code, message }, or a string on a 500
console.log(JSON.stringify(data, null, 2));
```

```python
import os, json, requests

res = requests.get(
    "https://api.hashnut.com/lite/v1/rates/usdt-eur",
    headers={"Authorization": "Bearer " + os.environ["HASHNUT_SECRET_KEY"]},
    timeout=30,
)
data = res.json()
if not res.ok:
    raise RuntimeError(f"{res.status_code} {data['error']}")  # {type, code, message}, or a string on a 500
print(json.dumps(data, indent=2))
```

```php
<?php
$ch = curl_init("https://api.hashnut.com/lite/v1/rates/usdt-eur");
curl_setopt_array($ch, [
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_HTTPHEADER => [
    "Authorization: Bearer " . getenv("HASHNUT_SECRET_KEY"),
  ],
]);
$data = json_decode(curl_exec($ch), true);
$status = curl_getinfo($ch, CURLINFO_HTTP_CODE);
if ($status >= 400) {
  throw new RuntimeException("$status " . json_encode($data['error'] ?? null)); // {type, code, message}, or a string on a 500
}
echo json_encode($data, JSON_PRETTY_PRINT);
```

Returns: A rate object: `rate` (store currency per USDT), `status`, `source` and when it was fetched.

### Verify webhook signatures

Every webhook has a `HashNut-Signature: t=<unix seconds>,v1=<hex>` header. `v1` is the HMAC-SHA256 of `<t>.<raw body>` with your signing secret (`whsec_…`, under **Developers → Webhooks**).

- Check it against the raw body before parsing.
- Refuse anything older than five minutes.
- Answer 400 when it doesn't match.
- There may be more than one `v1` while a secret is being rotated; any match is enough.

```javascript
import { createHmac, timingSafeEqual } from "node:crypto";

/** rawBody: the request body exactly as received (a string, not parsed JSON). */
export function verifyHashNutWebhook(rawBody, header, secret, toleranceSeconds = 300) {
  const parts = Object.fromEntries(header.split(",").map((p) => p.trim().split("=")));
  const t = Number(parts.t);
  const sigs = header.split(",").map((p) => p.trim()).filter((p) => p.startsWith("v1=")).map((p) => p.slice(3));
  if (!t || !sigs.length) return false;
  if (Math.abs(Date.now() / 1000 - t) > toleranceSeconds) return false;
  const expected = Buffer.from(createHmac("sha256", secret).update(`${t}.${rawBody}`).digest("hex"));
  return sigs.some((s) => s.length === expected.length && timingSafeEqual(Buffer.from(s), expected));
}
```

```python
import hmac, hashlib, time

def verify_hashnut_webhook(raw_body: bytes, header: str, secret: str, tolerance_seconds: int = 300) -> bool:
    """raw_body: the request body exactly as received."""
    parts = [p.strip().split("=", 1) for p in header.split(",") if "=" in p]
    t = next((int(v) for k, v in parts if k == "t" and v.isdigit()), 0)
    sigs = [v for k, v in parts if k == "v1"]
    if not t or not sigs or abs(time.time() - t) > tolerance_seconds:
        return False
    expected = hmac.new(secret.encode(), str(t).encode() + b"." + raw_body, hashlib.sha256).hexdigest()
    return any(hmac.compare_digest(s, expected) for s in sigs)
```

```php
<?php
/** $rawBody: the request body exactly as received, e.g. file_get_contents('php://input'). */
function verify_hashnut_webhook(string $rawBody, string $header, string $secret, int $tolerance = 300): bool {
  $t = 0;
  $sigs = [];
  foreach (explode(',', $header) as $part) {
    [$k, $v] = array_pad(explode('=', trim($part), 2), 2, '');
    if ($k === 't') $t = (int) $v;
    if ($k === 'v1') $sigs[] = $v;
  }
  if (!$t || !$sigs || abs(time() - $t) > $tolerance) return false;
  $expected = hash_hmac('sha256', $t . '.' . $rawBody, $secret);
  foreach ($sigs as $s) if (hash_equals($expected, $s)) return true;
  return false;
}
```

```go
package hashnut

import (
	"crypto/hmac"
	"crypto/sha256"
	"encoding/hex"
	"math"
	"strconv"
	"strings"
	"time"
)

// VerifyWebhook checks the HashNut-Signature header against the raw request body.
func VerifyWebhook(rawBody []byte, header, secret string, tolerance time.Duration) bool {
	var t int64
	var sigs []string
	for _, part := range strings.Split(header, ",") {
		kv := strings.SplitN(strings.TrimSpace(part), "=", 2)
		if len(kv) != 2 {
			continue
		}
		switch kv[0] {
		case "t":
			t, _ = strconv.ParseInt(kv[1], 10, 64)
		case "v1":
			sigs = append(sigs, kv[1])
		}
	}
	if t == 0 || len(sigs) == 0 || math.Abs(float64(time.Now().Unix()-t)) > tolerance.Seconds() {
		return false
	}
	mac := hmac.New(sha256.New, []byte(secret))
	mac.Write([]byte(strconv.FormatInt(t, 10) + "."))
	mac.Write(rawBody)
	expected := hex.EncodeToString(mac.Sum(nil))
	for _, s := range sigs {
		if hmac.Equal([]byte(s), []byte(expected)) {
			return true
		}
	}
	return false
}
```

See [Webhooks](https://business.hashnut.com/docs/webhooks) for event types and retries.
