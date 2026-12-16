# Unclaimed payments, refunds and receipts

From the HashNut docs (https://business.hashnut.com/docs). Generated from the docs source; don't edit by hand.

## Unclaimed payments
URL: https://business.hashnut.com/docs/unclaimed

Payments that don't fit an order cleanly — too little, too much, too late, twice, or with nothing to match — wait here for you to decide.

### In the dashboard

Open **Payments → Unclaimed**. For each payment you can:

- **Match** it to an order;
- **Accept as paid**;
- **Mark refunded** after you've sent the money back from your wallet;
- or **Dismiss** it.

Every change is recorded and sent as a `payment.unmatched.updated` webhook.

> Only supported stablecoins on your enabled networks are tracked. Native coins, other tokens and transfers from before you added the address don't appear here.

### Payments still being sorted

With exact amounts on, a payment that doesn't match can wait a few minutes before it shows up here, until the other orders on the same address finish. Meanwhile:

- The top of this page shows how many and the amounts — for example *“1 payment is still being sorted (25.00 USDC)”*.
- The details of the orders it could belong to under **Transactions** show it too.
- Your balance already includes it.

### Unmatched payments

Some transfers can't be applied to an order automatically:

- an overpayment;
- a payment after the order closed;
- a second payment;
- the wrong currency;
- a transfer with no order.

They appear under **Payments → Unclaimed**, where you can **Match to order**, **Accept as paid**, **Mark refunded** or **Dismiss**. The API gives read access.

`GET /v1/unmatched_payments`

Filters: `status`, `kind`, `limit`, `starting_after`. Very small transfers can be dismissed automatically; they're listed with status `dismissed`.

`GET /v1/unmatched_payments/{id}`

Unmatched payment:

```json
{
  "id": "unc_T3hVq8Lw0Bza",
  "object": "unmatched_payment",
  "kind": "overpaid",
  "status": "open",
  "amount": 5,
  "amount_str": "5.00",
  "amount_units": "5000000",
  "decimals": 6,
  "expected_amount": 40,
  "asset": "USDT",
  "network": "tron-nile",
  "receiving_address": "TQ2b...k8Xw",
  "from_address": "TJx3...pQ7a",
  "transaction": null,
  "order": "ord_9QzK2mVt7LpA",
  "note": "",
  "refunds": [],
  "buyer_contact": null,
  "created": 1796530012,
  "resolved": null
}
```

| kind | Meaning |
| --- | --- |
| `overpaid` | The order was paid with more than its amount. The order is paid; this is the extra. |
| `underpaid` | The order expired before the full amount arrived. |
| `late` | Arrived after the order expired or was canceled and wasn't applied automatically. |
| `duplicate` | Arrived for an order that was already paid. |
| `unmatched` | No order could be identified, or the currency doesn't match. |

| status | Meaning |
| --- | --- |
| `open` | Waiting for your review. |
| `matched` | Applied to an order. |
| `refunded` | Marked as refunded with a verified transaction. |
| `dismissed` | Closed without action (the funds stay in your wallet). |

`amount` is a JSON number; `amount_str` and `amount_units` give the exact value (see [the order object](https://business.hashnut.com/docs/api-orders#order-object)).

`buyer_contact` holds the email and refund address a buyer can leave on the checkout when their order expires short.

Only listed stablecoins on supported networks, sent to your receiving addresses, are tracked. Native coins and other tokens never appear here.

---

## Refunds
URL: https://business.hashnut.com/docs/refunds

You send refunds from your own wallet, because the money is already there. HashNut records the refund and checks it on-chain.

### From the dashboard

1. Open the payment under **Transactions** and choose **Refund**.
2. Send the amount from the receiving address's wallet to the buyer's payment address (shown on the page).
3. Paste the transaction hash. HashNut checks it on-chain: `pending`, then `confirmed` or `invalid`.

You can refund part of a payment, more than once, up to the amount paid. Refunding to a different address needs a reason, and the account owners are notified.

### Refunds

HashNut never holds your funds, so you send a refund yourself and HashNut records and verifies it.

1. Send the stablecoin **from the order's receiving address** back to the buyer, on the same network and in the same asset. The easiest way is **Transactions → Refund** in the dashboard, which opens your wallet with the transfer filled in and records it automatically.
2. If you sent it another way, record it with the API (or **Record refund** in the dashboard) using the refund's transaction hash.
3. HashNut checks the transaction on-chain. The refund is `pending` until it is final, then `confirmed`; a transaction that doesn't match becomes `invalid` and doesn't count.

`POST /v1/orders/{id}/refunds`

- `transaction` (string, required): Hash of the refund transaction you already sent.
- `amount` (number or string, required): Amount refunded in USDT or USDC, for example `18.5` (not the smallest unit). Send a string such as `"18.5"` for exact values. Partial refunds are allowed; the total can't exceed what was received.
- `to` (string): Destination. Default: the address that paid. If the order was paid from several addresses, any of them counts.
- `reason` (string): Required when `to` is not an address that paid (for example, the buyer paid from an exchange). All owners are notified of refunds to other addresses.

```bash
curl https://api.hashnut.com/lite/v1/orders/ord_9QzK2mVt7LpA/refunds \
  -H "Authorization: Bearer $HASHNUT_SECRET_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: refund-1002-1" \
  -d '{ "amount": 18, "transaction": "9a7e...41bc" }'
```

```javascript
const res = await fetch(`https://api.hashnut.com/lite/v1/orders/${orderId}/refunds`, {
  method: "POST",
  headers: {
    Authorization: `Bearer ${process.env.HASHNUT_SECRET_KEY}`,
    "Content-Type": "application/json",
    "Idempotency-Key": "refund-1002-1",
  },
  body: JSON.stringify({ amount: 18, transaction: "9a7e...41bc" }),
});
const refund = await res.json();
```

```php
$ch = curl_init("https://api.hashnut.com/lite/v1/orders/" . urlencode($orderId) . "/refunds");
curl_setopt_array($ch, [
  CURLOPT_POST => true,
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_HTTPHEADER => [
    "Authorization: Bearer " . getenv("HASHNUT_SECRET_KEY"),
    "Content-Type: application/json",
    "Idempotency-Key: refund-1002-1",
  ],
  CURLOPT_POSTFIELDS => json_encode(["amount" => 18, "transaction" => "9a7e...41bc"]),
]);
$refund = json_decode(curl_exec($ch), true);
```

Response · 201:

```json
{
  "object": "refund",
  "order": "ord_9QzK2mVt7LpA",
  "amount": 18,
  "asset": "USDT",
  "network": "tron-nile",
  "transaction": "9a7e...41bc",
  "to": "TJx3...pQ7a",
  "status": "pending",
  "reason": null,
  "created": 1796533000
}
```

- Sends `order.refunded` and `order.refund.updated` right away, and `order.refund.updated` again when the status changes.
- The order keeps `status: paid` and gets `exception: partially_refunded` or `refunded`.
- List refunds with `GET /v1/orders/{id}/refunds`.

> **Before sending a second refund**, check existing refunds. A `pending` refund may still confirm.

### Refunds in plugins and platforms

A platform's own Refund button doesn't move crypto. Send the refund from your wallet and record it in HashNut as above; then, in the platform:

| Platform | After you record the refund in HashNut |
| --- | --- |
| WooCommerce | Nothing to do: the store order gets a note for each refund, and a full refund marks it Refunded. |
| PrestaShop | Record the refund in the PrestaShop order too. |
| Easy Digital Downloads | Mark the EDD order refunded. |
| WHMCS | The invoice gets a note with the refund transaction. Mark the invoice refunded in WHMCS yourself if needed. |
| FOSSBilling, Paymenter | Recording it in HashNut is enough; update the invoice in the platform yourself if you need to. |
| GiveWP | GiveWP's refund button doesn't move crypto. Recording it in HashNut is enough. |
| Paid Memberships Pro | Record the refund in the PMPro order too. |
| Epay / Epusdt | `api.php?act=refund` isn't supported; refund from the HashNut dashboard. |

---

## Receipts
URL: https://business.hashnut.com/docs/receipts

Every paid order has a receipt page buyers can open, print or save as PDF.

### What's on a receipt

- Your logo and business name, the amount and the date it was paid.
- How it was paid (for example **USDT on Tron · Wallet**), the receipt number and the items.
- The network, your receiving address and the transaction, linked to the block explorer.
- Refunds, if any, and your support email.

Receipts live at `https://pay.hashnut.com/r/…`. Sandbox receipts are marked **Test payment**. Buyers can also ask for the receipt by email on the payment page.

### Your logo

Upload it under **Settings → Business** (PNG, JPG or WebP, at least 128 × 128, up to 1 MB). It appears on the checkout, receipts and buyer emails. Without a logo we show your initials.
