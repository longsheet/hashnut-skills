# Payment links (no code)

From the HashNut docs (https://business.hashnut.com/docs). Generated from the docs source; don't edit by hand.

## Payment links
URL: https://business.hashnut.com/docs/payment-links

A payment link is a hosted checkout page you can share anywhere. One link can be used by any number of buyers; each buyer gets their own order.

### Create a link in the dashboard

1. Add products under **Product catalogue** (name, optional description, USD price).
2. Open **Payments → Payment links** and create a link. Choose the products and quantities. All selected items become one order.
3. Choose the currencies, the networks (only networks with a receiving address can be enabled) and the payment methods: wallet, QR code, or both.
4. Choose what the buyer sees after paying: a confirmation page, or a redirect to your site. Use `{ORDER_ID}` in the redirect URL to receive the HashNut order ID.
5. Copy the link and share it. You can disable it at any time; orders already created are not affected.

> Opening a link does not create a payment in **Transactions**. An order from a link is created, and `order.created` is sent, once the buyer chooses how to pay.

### Custom fields

Ask buyers for details you need to fulfill the order, like a player ID, a username or your store's order number. Buyers fill them in on the first screen of the checkout, before they choose how to pay.

- **Set up:** in the link editor, open **Payment page › Options** and turn on **Custom fields**. Add up to 3 fields. Each has a label (up to 40 characters), a type (**Text**, **Numbers only** or **Email**) and is required or optional.
- **What buyers can enter:** Text up to 100 characters. Numbers only is 1–32 digits and keeps leading zeros (`0012` stays `0012`). Email must be a valid address.
- **Locked once the buyer chooses how to pay.** Until then buyers can change their answers. To change them later, the buyer contacts you.
- **One set of answers per order,** even when the link has several products.
- **Where you see them:** the payment's details in **Transactions** (**Provided by customer**), the **Customer details** column of CSV exports (**Transactions › Export** and the payments report), **Payment received** emails and Telegram messages, and `custom_fields` on the [API order](https://business.hashnut.com/docs/api-orders#order-object) and in webhooks. They are not shown on receipts or added to your redirect URL.
- **Telegram masks email answers.** An Email answer shows as `a***@example.com` in Telegram messages, because everyone in the chat can read them. The dashboard, CSV exports, emails, the API and webhooks show the full address.
- **Editing the link later** doesn't change existing orders. Each order keeps the fields it was created with.

> Answers are typed by the buyer and not verified. Check them against your own records before you deliver. Labels that ask for passwords, codes, wallet keys or ID documents are not allowed.

### Manage links with the API

`POST /v1/payment_links`

- `items` (array, required): 1–20 items. Each has `name`, `price` (USD, 0.01–100,000 after rounding to cents) and optional `quantity` (integer 1–99, default 1).
- `networks` (array of strings): Network IDs buyers can pay on, for example `["ethereum-sepolia","bsc-testnet"]`. Default: every network with a receiving address in this environment. For one network you can send `network` instead.
- `assets` (array of strings): `USDT` and/or `USDC`. Default: both. For one currency you can send `asset` instead.
- `redirect_url` (string): An `http(s)` URL to send the buyer to after paying. Without it the buyer sees a confirmation page.
- `cancel_url` (string): `http(s)` URL for the back link at the top of the checkout.
- `business_name` (string): Name shown on the checkout. Default: your business name.

```bash
curl https://api.hashnut.com/lite/v1/payment_links \
  -H "Authorization: Bearer $HASHNUT_SECRET_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: link-workshop-2026" \
  -d '{
    "items": [{ "name": "Workshop ticket", "price": 25, "quantity": 1 }],
    "networks": ["ethereum-sepolia"],
    "assets": ["USDC"]
  }'
```

```javascript
const res = await fetch("https://api.hashnut.com/lite/v1/payment_links", {
  method: "POST",
  headers: {
    Authorization: `Bearer ${process.env.HASHNUT_SECRET_KEY}`,
    "Content-Type": "application/json",
    "Idempotency-Key": "link-workshop-2026",
  },
  body: JSON.stringify({
    items: [{ name: "Workshop ticket", price: 25, quantity: 1 }],
    networks: ["ethereum-sepolia"],
    assets: ["USDC"],
  }),
});
const link = await res.json(); // share link.url
```

```php
$ch = curl_init("https://api.hashnut.com/lite/v1/payment_links");
curl_setopt_array($ch, [
  CURLOPT_POST => true,
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_HTTPHEADER => [
    "Authorization: Bearer " . getenv("HASHNUT_SECRET_KEY"),
    "Content-Type: application/json",
    "Idempotency-Key: link-workshop-2026",
  ],
  CURLOPT_POSTFIELDS => json_encode([
    "items" => [["name" => "Workshop ticket", "price" => 25, "quantity" => 1]],
    "networks" => ["ethereum-sepolia"],
    "assets" => ["USDC"],
  ]),
]);
$link = json_decode(curl_exec($ch), true); // share $link["url"]
```

Response · 201:

```json
{
  "id": "plink_x4Gt7Qm2Rk9a",
  "object": "payment_link",
  "active": true,
  "url": "https://pay.hashnut.com/l/plink_x4Gt7Qm2Rk9a",
  "name": "Workshop ticket",
  "items": [{ "name": "Workshop ticket", "price": 25, "quantity": 1 }],
  "redirect_url": null,
  "cancel_url": null,
  "networks": ["ethereum-sepolia"],
  "assets": ["USDC"],
  "created": 1796529600
}
```

| Endpoint | Description |
| --- | --- |
| `GET /v1/payment_links` | All links in this environment (not paginated; `has_more` is always `false`). |
| `GET /v1/payment_links/{id}` | One link. |
| `POST /v1/payment_links/{id}` | Update `active`, `networks` and/or `assets`. Send `{"active": false}` to disable. Fields you omit keep their value. |

Orders created from a link have `payment_link` set to the link ID.

Errors: `invalid_items`, `invalid_network`, `invalid_asset`, `asset_not_on_network`, `invalid_redirect_url`, `invalid_cancel_url`, `link_not_found`.
