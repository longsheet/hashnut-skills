# Plugins and platforms

From the HashNut docs (https://business.hashnut.com/docs). Generated from the docs source; don't edit by hand.

## Plugins and platforms
URL: https://business.hashnut.com/docs/plugins

Ready-made plugins for stores, billing systems, donation and membership sites, plus a compatible API for Epay and Epusdt systems. No code to write: install, paste a key, and orders update by themselves.

### Set up any plugin

You need a HashNut account with a receiving address on at least one network. Then four steps, the same for every platform:

1. **Checkout.** Set up **Payments › Checkout**: the coins, networks and ways to pay buyers see, and where they go after paying.

   - Every plugin and every API order uses this one setting.
   - Networks without a receiving address are marked — add one right there.
   - The payment window (how long a buyer has to pay) is under **Settings → Payments**.
2. **Environment.** **Sandbox** (test networks, no real money) or **Production**. Each has its own keys; the plugin's test or sandbox mode uses your Sandbox key.
3. **Connect your site.**

   - WooCommerce, Easy Digital Downloads, GiveWP and Paid Memberships Pro: **Apps → *the plugin* → Set up** does it for you. Enter your site address, and HashNut creates a key just for this site and adds its webhook endpoint. Endpoints you already have keep working.
   - Other platforms: create a secret key in **Developers → API keys**. In **Developers → Webhooks**, add the webhook address given in the platform's section.

   Copy the secret key (it's shown once) and the webhook signing secret.
4. **Install the plugin and fill in its settings.**

   - Download it from **Apps** or the table below and install it the platform's usual way.
   - Choose the same environment, and paste the key and signing secret.
   - For the WordPress plugins, click **Check connection** back in HashNut.

Test in Sandbox with test tokens first, then do the same in Production.

### All platforms

| Platform | Good for | Version | Download | Docs |
| --- | --- | --- | --- | --- |
| **WooCommerce** | WordPress stores | 0.3.6 | [ZIP](https://business.hashnut.com/downloads/hashnut-crypto-for-woocommerce-0.3.6.zip) | [Online stores › WooCommerce](https://business.hashnut.com/docs/online-stores#woocommerce) |
| **PrestaShop** | PrestaShop stores | 0.1.0 | [ZIP](https://business.hashnut.com/downloads/hashnut-prestashop-0.1.0.zip) | [Online stores › PrestaShop](https://business.hashnut.com/docs/online-stores#prestashop) |
| **Easy Digital Downloads** | Downloads and licenses on WordPress | 0.1.1 | [ZIP](https://business.hashnut.com/downloads/hashnut-crypto-for-edd-0.1.1.zip) | [Online stores › Easy Digital Downloads](https://business.hashnut.com/docs/online-stores#edd) |
| **WHMCS** | Hosting invoices (beta) | 0.1.1 | [ZIP](https://business.hashnut.com/downloads/hashnut-whmcs-0.1.1.zip) | [Hosting and billing › WHMCS](https://business.hashnut.com/docs/hosting-billing#whmcs) |
| **FOSSBilling** | Hosting invoices | 0.1.0 | [ZIP](https://business.hashnut.com/downloads/hashnut-fossbilling-0.1.0.zip) | [Hosting and billing › FOSSBilling](https://business.hashnut.com/docs/hosting-billing#fossbilling) |
| **Paymenter** | Hosting invoices | 0.1.0 | [ZIP](https://business.hashnut.com/downloads/hashnut-paymenter-0.1.0.zip) | [Hosting and billing › Paymenter](https://business.hashnut.com/docs/hosting-billing#paymenter) |
| **GiveWP** | Donations on WordPress | 0.1.1 | [ZIP](https://business.hashnut.com/downloads/hashnut-crypto-for-give-0.1.1.zip) | [Donations and memberships › GiveWP](https://business.hashnut.com/docs/donations-memberships#givewp) |
| **Paid Memberships Pro** | Memberships on WordPress | 0.1.2 | [ZIP](https://business.hashnut.com/downloads/hashnut-crypto-for-pmpro-0.1.2.zip) | [Donations and memberships › Paid Memberships Pro](https://business.hashnut.com/docs/donations-memberships#pmpro) |
| **Epay / Epusdt** | Sub2API, New API, Xboard, Dujiao-Next and other Epay or Epusdt systems | — | Built in: turn it on in **Apps** | [Epay / Epusdt](https://business.hashnut.com/docs/epay) |
| **n8n** | Workflows that start when a payment arrives | 0.1.0 | [TGZ](https://business.hashnut.com/downloads/n8n-nodes-hashnut-0.1.0.tgz) | [n8n](https://business.hashnut.com/docs/n8n) |

Writing your own integration instead? See [Orders from your server](https://business.hashnut.com/docs/api-orders). Refunds work the same for every platform: see [Refunds](https://business.hashnut.com/docs/refunds#in-your-platform).

---

## Online stores
URL: https://business.hashnut.com/docs/online-stores

Plugins for **WooCommerce**, **PrestaShop** and **Easy Digital Downloads**. Buyers pay in USDT or USDC on the HashNut checkout, and the store order updates by itself.

Setup is the same four steps for every platform — see [Plugins and platforms](https://business.hashnut.com/docs/plugins#set-up). Each section below covers only what's specific to that store.

- **Repeat purchases:** each order is paid once. Crypto can't be charged automatically, so for repeat purchases send a new order or a [payment link](https://business.hashnut.com/docs/payment-links).
- **Refunds:** send the money back from your wallet and record it in HashNut — see [Refunds](https://business.hashnut.com/docs/refunds#in-your-platform).

### WooCommerce

**HashNut Crypto for WooCommerce** (v0.3.6) adds “Pay with crypto (stablecoins)” to your WooCommerce checkout. Buyers pay in USDT or USDC on the HashNut checkout and return to your store.

#### Requirements

- WordPress 6.3+, PHP 7.4+, WooCommerce (tested up to 11.3).
- Store currency **USD** (1:1), **NGN**, or one of the other [supported currencies](https://business.hashnut.com/docs/online-stores#woocommerce-supported-currencies) (converted at a market or manual rate).
- The plugin ZIP — download it in the last setup step (**Apps → WooCommerce**).

#### Set up

Open **Apps → WooCommerce → Set up** and go through its [four setup steps](https://business.hashnut.com/docs/plugins#set-up). The last one gives you the plugin ZIP.

In the “Connect your store” step, HashNut names the key after the store's domain. It sends webhooks to `https://your-store/wp-json/hashnut-crypto/v1/webhook`.

Then, in WordPress:

1. In WordPress, go to **Plugins → Add New → Upload Plugin** and activate it.
2. In **WooCommerce → Settings → Payments → HashNut Crypto**, choose the same environment, paste the key and signing secret, and click Save.
3. Back in HashNut, click **Check connection**.

To see or change anything later — or make a new key — open **Apps → WooCommerce → Manage**.

#### Settings

| Setting | Description |
| --- | --- |
| Environment | Sandbox or Production. Each has its own secret key and webhook secret. |
| Rate | **Market rate**: the rate for your store currency from HashNut's rate service (see [Exchange rate](https://business.hashnut.com/docs/online-stores#woocommerce-ngn-rate) below), refreshed about every 5 minutes. **Manual rate only**: your rate. |
| Adjustment (%) | Applied to the market rate. −2 means buyers pay about 2% more. |
| Manual / fallback rate | Store currency per 1 USD. Used when no market rate is available. Set it, or the payment method is hidden when quotes fail. |
| Debug log | **WooCommerce → Status → Logs**, source `hashnut-crypto`. Keys are never logged. |

Conversion: store total ÷ rate, rounded up to the cent. The buyer pays that USD amount in USDT or USDC.

#### Exchange rate (NGN)

For NGN stores the plugin asks HashNut for the USDT/NGN rate.

- **HashNut uses the Nigerian market rate** — what USDT actually sells for in Nigeria, from local exchanges (Quidax and Luno).
- International prices (CoinGecko, Coinbase) are only used as a safety check. A market rate below them, or more than 25% above them, is treated as a source error and not used.

**Why the market rate:** international sites quote about 1,366 NGN per USD, but USDT sells for about 1,490 NGN in Nigeria.

- With the international price, a ₦20,000 item cost the buyer 14.65 USDT — about ₦21,800 worth of USDT in Nigeria, roughly 9% more than paying in naira.
- With the market rate it costs about 13.41 USDT.

**When the market sources disagree:**

- Within 3%: HashNut uses the average.
- 3–10% apart: it uses the lowest rate (fewer NGN per USD, so your store never gets less) and shows a warning in the plugin settings.
- More than that, or a single source jumps more than 5%: it keeps the last good rate for up to an hour.

If HashNut can't be reached, the plugin asks the same sources itself, with the same safety check, then uses your fallback rate.

The plugin settings show both numbers, for example “Nigerian market rate 1,492 (Quidax, Luno) · International reference 1,366 (+9.2%)”.

Every store order records the rate, where it came from and when, in the order notes. The same endpoint is public and needs no key:

```bash
curl https://api.hashnut.com/lite/v1/rates/usdt-ngn
```

```javascript
const rate = await (await fetch("https://api.hashnut.com/lite/v1/rates/usdt-ngn")).json();
// rate.rate = NGN per 1 USD, rate.status = "ok" | "warning" | "stale" | "unavailable"
```

```php
$rate = json_decode(file_get_contents("https://api.hashnut.com/lite/v1/rates/usdt-ngn"), true);
// $rate["rate"] = NGN per 1 USD, $rate["status"] = "ok" | "warning" | "stale" | "unavailable"
```

| Field | Description |
| --- | --- |
| `rate` | NGN per 1 USD, two decimals. `null` when no rate is available. |
| `status` | `ok`, `warning` (sources disagree, lowest used), `stale` (last good rate) or `unavailable`. |
| `source` | How the rate was made, like `avg(quidax,luno)`. |
| `rule`, `spread_pct`, `warning` | Which rule picked the rate (`avg`, `min`, `single`, `last_good` or `none`), how far apart the sources were in percent, and a note when something is off (otherwise `null`). |
| `updated` | Unix time of the rate. |
| `sources` | What each market source said (`id`, `name`, `rate`, `error`, `at`). |
| `reference` | The international reference used as a safety check: `rate`, `source` and its `sources`. `rate` is `null` when it couldn't be read (the market rate is used without the check). |
| `premium_pct` | How much higher the rate is than the international reference, in percent (for example `9.26`). |

#### Other store currencies

For every other supported currency, HashNut checks three sources every minute: **Wise** (the USD mid-market rate), **CoinGecko** and **Coinbase** (USDT). USDT and USDC both count as 1 USD.

- At least two sources need to answer in the same check.
- With three, a source more than 3% from the middle one is left out; the rest are averaged if they're within 3% of each other.
- With two, they're averaged if they're within 3%.
- Otherwise HashNut keeps the last good rate for up to an hour, counted from the last check where two sources agreed.
- After that hour, rates for that currency are paused. HashNut is hidden at your checkout, and the plugin settings say “Rates for EUR are paused — checking again in a minute”.
- A new rate more than 10% away from the last good one isn't used right away. It's used once the next check, about a minute later, gets the same rate again (within 3%) from at least two sources.
- Quotes saved from earlier checks never count as that confirmation and don't restart the hour.

- **HashNut can't be reached:** the plugin asks CoinGecko and Coinbase itself, with the same 3% rule.
- **Manual rate and +/- adjustment:** work for every currency.
- **Currencies with no decimals (like JPY) or three (like KWD):** converted the same way — store total ÷ rate, rounded up to the cent.
- **Rounding:** the rate has 8 significant digits (for example 0.92345678 or 155.23457). On totals in the tens of thousands, the USD amount can differ by a cent from one worked out with an unrounded rate.
- **Rate endpoint:** same shape as USDT/NGN — `/v1/rates/usdt-eur`, `/v1/rates/usdt-jpy` and so on.

#### Supported currencies

Every national currency that at least two of the sources quote. This list comes from `GET /v1/rates/currencies` (public, no key).

HashNut doesn't support stores priced in RUB, BYN, IRR, KPW, SYP or CUP, even with a manual rate.

145 currencies. Each shows how many of the sources quote it.

- `USD` 1:1
- `NGN` Nigerian market rate
- `AED` 3 sources
- `AFN` 2 sources
- `ALL` 2 sources
- `AMD` 3 sources
- `ANG` 2 sources
- `AOA` 3 sources
- `ARS` 3 sources
- `AUD` 3 sources
- `AWG` 2 sources
- `AZN` 3 sources
- `BAM` 3 sources
- `BBD` 2 sources
- `BDT` 3 sources
- `BGN` 3 sources
- `BHD` 3 sources
- `BIF` 2 sources
- `BMD` 3 sources
- `BND` 2 sources
- `BOB` 3 sources
- `BRL` 3 sources
- `BSD` 2 sources
- `BTN` 2 sources
- `BWP` 2 sources
- `BZD` 2 sources
- `CAD` 3 sources
- `CDF` 2 sources
- `CHF` 3 sources
- `CLP` 3 sources
- `CNY` 3 sources
- `COP` 3 sources
- `CRC` 3 sources
- `CVE` 2 sources
- `CZK` 3 sources
- `DJF` 2 sources
- `DKK` 3 sources
- `DOP` 3 sources
- `DZD` 2 sources
- `EGP` 3 sources
- `ERN` 2 sources
- `ETB` 3 sources
- `EUR` 3 sources
- `FJD` 2 sources
- `FKP` 2 sources
- `GBP` 3 sources
- `GEL` 3 sources
- `GHS` 3 sources
- `GIP` 2 sources
- `GMD` 2 sources
- `GNF` 2 sources
- `GTQ` 3 sources
- `GYD` 2 sources
- `HKD` 3 sources
- `HNL` 3 sources
- `HTG` 2 sources
- `HUF` 3 sources
- `IDR` 3 sources
- `ILS` 3 sources
- `INR` 3 sources
- `IQD` 2 sources
- `ISK` 3 sources
- `JMD` 3 sources
- `JOD` 3 sources
- `JPY` 3 sources
- `KES` 3 sources
- `KGS` 2 sources
- `KHR` 3 sources
- `KMF` 2 sources
- `KRW` 3 sources
- `KWD` 3 sources
- `KYD` 2 sources
- `KZT` 3 sources
- `LAK` 2 sources
- `LBP` 3 sources
- `LKR` 3 sources
- `LRD` 2 sources
- `LSL` 2 sources
- `LYD` 2 sources
- `MAD` 3 sources
- `MDL` 3 sources
- `MGA` 3 sources
- `MKD` 2 sources
- `MMK` 3 sources
- `MNT` 2 sources
- `MOP` 2 sources
- `MRU` 2 sources
- `MUR` 2 sources
- `MVR` 2 sources
- `MWK` 2 sources
- `MXN` 3 sources
- `MYR` 3 sources
- `MZN` 2 sources
- `NAD` 2 sources
- `NIO` 2 sources
- `NOK` 3 sources
- `NPR` 2 sources
- `NZD` 3 sources
- `OMR` 2 sources
- `PAB` 2 sources
- `PEN` 3 sources
- `PGK` 3 sources
- `PHP` 3 sources
- `PKR` 3 sources
- `PLN` 3 sources
- `PYG` 2 sources
- `QAR` 2 sources
- `RON` 3 sources
- `RSD` 2 sources
- `RWF` 2 sources
- `SAR` 3 sources
- `SBD` 2 sources
- `SCR` 2 sources
- `SDG` 2 sources
- `SEK` 3 sources
- `SGD` 3 sources
- `SHP` 2 sources
- `SOS` 2 sources
- `SRD` 2 sources
- `SVC` 3 sources
- `SZL` 2 sources
- `THB` 3 sources
- `TJS` 2 sources
- `TMT` 2 sources
- `TND` 2 sources
- `TOP` 2 sources
- `TRY` 3 sources
- `TTD` 2 sources
- `TWD` 3 sources
- `TZS` 2 sources
- `UAH` 3 sources
- `UGX` 3 sources
- `UYU` 3 sources
- `UZS` 3 sources
- `VES` 2 sources
- `VND` 3 sources
- `VUV` 2 sources
- `WST` 2 sources
- `XAF` 3 sources
- `XCD` 2 sources
- `XOF` 3 sources
- `XPF` 2 sources
- `YER` 2 sources
- `ZAR` 3 sources
- `ZMW` 3 sources

#### Order status sync

| HashNut | WooCommerce order |
| --- | --- |
| Paid (including overpaid) | Processing, with a note of amount, currency, network and transaction |
| Partly paid | On hold, with a note of paid and remaining amounts |
| Expired or canceled unpaid | Cancelled; stock is restored |
| Time ran out while a payment waits for your review in HashNut (0.3.6) | On hold with a note “HashNut received 12.50 USDT. Waiting for you to confirm it in HashNut.” Stock stays reserved. Match it to this order → Processing; match it elsewhere, refund or dismiss it → Cancelled |
| Paid after the store order was cancelled | On hold with a note: check stock, then fulfil manually or refund |
| Paid, but you changed the order’s total or currency after the payment started | On hold with a note showing both amounts: check the order, then fulfil manually or refund |
| Refund recorded | A note per refund; fully refunded → Refunded |
| Store order cancelled by you | The HashNut order is canceled too |

- If a webhook is late, the plugin also checks the order when the buyer returns to the “Order received” page.
- Duplicate webhooks don't repeat actions.
- WooCommerce's Refund button doesn't move crypto. Refund in HashNut (**Transactions → Refund**) and the store order is updated automatically.

#### Troubleshooting

| Problem | Check |
| --- | --- |
| Payment method doesn't appear | Gateway enabled, key set for the selected environment, store currency in [Supported currencies](https://business.hashnut.com/docs/online-stores#woocommerce-supported-currencies), and a rate available (market rate not paused, or a manual / fallback rate set). |
| Checkout fails to start | A receiving address exists on an enabled network in the same environment, and Payments › Checkout has a currency enabled. |
| Paid but store order unchanged | **Recent deliveries** in HashNut, the webhook URL and the secret for this environment, plugin logs. |
| Store is in “Coming soon” mode | Webhooks still reach the store. Test while logged in as the admin. |

### PrestaShop

**HashNut for PrestaShop** (v0.1.0) adds “Pay with crypto (USDT / USDC)” to your checkout. The order moves to **Payment accepted** when the payment is confirmed.

#### Requirements

- PrestaShop 9 (tested with 9.2.1). The module also declares PrestaShop 8 support, but 8.x hasn't been tested yet.
- Store currency **USD**; **NGN** (HashNut's Nigerian market rate); or another currency, converted with the exchange rates in **International → Localization → Currencies** (USD must be installed there too).

#### Set up in PrestaShop

1. Download `hashnut-prestashop-0.1.0.zip` from **Apps → PrestaShop**.
2. In the PrestaShop back office, open **Modules → Module Manager → Upload a module** and drop the zip in. Click **Configure** when it's installed.
3. Leave **Sandbox** on for now. Paste a secret key from HashNut **Developers → API keys** and the signing secret from **Developers → Webhooks**, then **Save**.

   - Saved keys show as “ends in …”.
   - Leave a box empty to keep what's saved.
4. The settings page shows your webhook address, `https://your-store.example/module/hashnutcrypto/webhook`. Add it as an endpoint in HashNut **Developers → Webhooks**.
5. Place a test order with test tokens. When it shows **Payment accepted**, turn Sandbox off and add your Production keys.

#### How a payment works

1. The buyer picks **Pay with crypto** and places the order. The order is created as **Awaiting crypto payment**, and a HashNut order is created for the total in US dollars.
2. The buyer pays in USDT or USDC on the HashNut page, then comes back to your order confirmation page.
3. HashNut's signed webhook arrives.

   - The order is marked paid only when the HashNut order is paid and its order ID, amount and cart all match what the module stored.
   - A repeated webhook doesn't add a second payment.
   - If the webhook is late, the confirmation page asks HashNut directly.

| What happens | PrestaShop order |
| --- | --- |
| Paid in full | Payment accepted; the payment's transaction ID is the on-chain transaction hash |
| Paid part of it | Awaiting crypto payment until the rest arrives |
| Expired without payment | Canceled |

Each order carries the store currency, total and exchange rate in the HashNut order's metadata, so you can match them later.

### Easy Digital Downloads

**HashNut Crypto for Easy Digital Downloads** (v0.1.1) adds “Crypto (USDT / USDC)” to your EDD checkout. Buyers pay on the HashNut page. The order completes and the download unlocks when the payment is confirmed.

#### Requirements

- WordPress 6.7+, PHP 7.4+, Easy Digital Downloads 3.x (tested with 3.7.3 on WordPress 7.2).
- Store currency **USD**, or **NGN** (converted with HashNut's Nigerian market rate). Other currencies hide the payment option.

#### Set up

Open **Apps → Easy Digital Downloads → Set up** and go through its [four setup steps](https://business.hashnut.com/docs/plugins#set-up). The last one gives you the plugin ZIP.

- EDD's **Test mode** uses your Sandbox keys.
- HashNut adds the webhook endpoint `https://your-site.example/wp-json/hashnut/v1/webhook`.

Then, in WordPress:

1. Upload the ZIP in **Plugins → Add New → Upload Plugin** and activate it.
2. In **Downloads → Settings → Payments**, enable **HashNut (USDT / USDC)**, then paste the key and secret under **HashNut** and save.
3. Back in HashNut, click **Check connection**.

#### How a purchase works

1. The buyer clicks **Purchase**. EDD records a pending order and HashNut creates an order for the total in US dollars.
2. The buyer pays in USDT or USDC on the HashNut page, from a wallet or an exchange.
3. HashNut sends a signed webhook.

   - The plugin completes the order only when the HashNut order is paid and its order ID, amount and EDD order number all match what the plugin stored.
   - The download link and receipt email go out as usual.
4. If the webhook is late, the plugin checks HashNut itself when the buyer comes back to your site.

| What happens | EDD order |
| --- | --- |
| Paid in full | Completed, with a note: amount, network, transaction |
| Paid part of it | Stays pending, with a note saying how much is still due; completes when the rest arrives |
| Expired or canceled without payment | Abandoned |
| Paid after it expired | Completed, with a note that the payment came late |

#### Currencies

- **USD** prices are charged as they are.
- **NGN** prices are converted with HashNut's Nigerian market rate and rounded up to the cent, so you never get less than the price.
- The rate and its source are saved on the HashNut order.

#### FAQ

- **I run GiveWP or Paid Memberships Pro on the same site.** They share the webhook address `/wp-json/hashnut/v1/webhook`, and each HashNut plugin picks up its own orders. WooCommerce has its own address, `/wp-json/hashnut-crypto/v1/webhook`.
- **Test first.** Turn on EDD's Test mode and use your Sandbox key; test networks only.
- **Something didn't update?** The order notes show every step. HashNut retries webhooks that fail.

---

## Hosting and billing
URL: https://business.hashnut.com/docs/hosting-billing

Gateways for **WHMCS**, **FOSSBilling** and **Paymenter**. Clients pay invoices in USDT or USDC, and the invoice is marked paid when the payment is confirmed.

Setup is the same four steps for every platform — see [Plugins and platforms](https://business.hashnut.com/docs/plugins#set-up). Each section below covers only what's specific to that system.

- **Renewals:** crypto can't be charged automatically, so renewals work the normal way for each system. It issues the renewal invoice before the due date and emails it, and the client pays it with HashNut (**Pay now**).
- **Refunds:** send the money back from your wallet and record it in HashNut — see [Refunds](https://business.hashnut.com/docs/refunds#in-your-platform).

### WHMCS

**HashNut for WHMCS** (v0.1.1) adds “Pay now with USDT or USDC” to your WHMCS invoices. The invoice is marked paid automatically when the payment is confirmed.

> **Beta.** This module has been tested only against a simulated WHMCS, not a real WHMCS install. Test it in Sandbox on your own install before you take real payments.

#### Requirements

- WHMCS 8.x, PHP 7.4+ with curl, and the WHMCS cron running (usually every 5 minutes).
- Any invoice currency:

  - **USD** is charged as it is.
  - Other currencies are converted with your WHMCS exchange rates (**Setup → Payments → Currencies**, USD must be in the list), or set the gateway's **Convert To For Processing** to USD.
- The module ZIP, `hashnut-whmcs-0.1.1.zip` — download it from **Apps → WHMCS**.

#### Install and connect

1. Unzip and upload the contents to your WHMCS root folder:

   - `modules/gateways/hashnut.php`
   - `modules/gateways/hashnut/`
   - `modules/gateways/callback/hashnut.php`
   - `includes/hooks/hashnut.php`
2. In WHMCS, go to **System Settings → Payment Gateways → All Payment Gateways** and activate **HashNut (USDT / USDC)**. Tick **Sandbox mode**.
3. Paste a Sandbox secret key (`sk_test_…`) from HashNut **Developers → API keys**. Leave **API base URL** as `https://api.hashnut.com/lite`.
4. In HashNut **Developers → Webhooks**, add the endpoint `https://your-whmcs.example/modules/gateways/callback/hashnut.php`. Then paste the **Signing secret** (`whsec_…`) into **Sandbox webhook secret**.
5. Pay a test invoice with test tokens. When it works, add the Production key and signing secret and untick **Sandbox mode**.

#### How a payment works

1. The client opens an invoice and clicks **Pay now**.

   - Only then the module creates a HashNut order for the invoice balance (`merchant_order_id` `whmcs-<invoice id>`, `metadata.whmcs_invoice_id`) and opens the HashNut checkout.
   - Clicking again reuses the open order.
2. The client pays. HashNut sends a webhook, and the module:

   - checks the signature;
   - reads the order back from the API;
   - adds the payment to the invoice. The transaction ID is `<HashNut order id>/<transaction hash>`.
3. If a webhook is missed, the WHMCS cron checks open HashNut orders and updates the invoice. Returning to the invoice after paying also checks once.

#### Underpaid, overpaid and late payments

The module follows HashNut's payment rules and writes a note on the invoice. Details are in WHMCS **Billing → Gateway Log**.

| What happened | Invoice |
| --- | --- |
| Paid in full | Paid. |
| Underpaid | Stays Unpaid. Note shows what arrived and what's left. The client can send the rest before the window closes. |
| Underpaid, window closed | Stays Unpaid. In HashNut **Payments → Unclaimed**, accept it as payment (the invoice then becomes Paid) or refund it. |
| Overpaid | Paid for the invoice amount. Note shows the extra; refund it from HashNut. |
| Paid after the window closed | Paid, with a “Late payment” note. |
| Money arrives after the invoice was cancelled | No payment is added. Re-open the invoice and add the payment, or refund it. |
| Invoice amount or currency changed after the client started paying | No payment is added. Note shows what the invoice owed when the payment started and what it owes now; add the payment by hand or refund it. |
| Refunded in HashNut | Note with the refund transaction. Mark the invoice refunded in WHMCS yourself if needed. |

#### Renewals in WHMCS

WHMCS creates the renewal invoice and emails it, and the client pays it with **Pay now**. Turn on invoice reminders in **Automation Settings** so clients are reminded before services are suspended.

#### Security

- Webhooks need a valid `HashNut-Signature` (HMAC-SHA256 with your signing secret, 5-minute window).
- The module then re-reads the order from the API, so a replayed or forged event can't mark an invoice paid.
- Each event is handled once, and each HashNut order adds at most one payment to an invoice.
- Production webhooks must use `https://`.

### FOSSBilling

**HashNut for FOSSBilling** (v0.1.0) lets clients pay invoices in USDT or USDC. The invoice is marked paid when the payment is confirmed.

#### Requirements

- FOSSBilling 0.8 (tested with 0.8.9), PHP with curl.
- Invoices in **USD**; **NGN** (HashNut's Nigerian market rate); or another currency with a rate in FOSSBilling's currency settings (USD must be set up there too).

#### Install and connect

1. Download `hashnut-fossbilling-0.1.0.zip` from **Apps → FOSSBilling** and copy its files into your FOSSBilling folder:

   - `library/Payment/Adapter/HashNut.php`
   - `library/HashNut/HashNutCommon.php`
   - `public/gateways/hashnut.svg`
2. In the FOSSBilling admin, open **Payment gateways**, install **HashNut** and note its ID.
3. Open it and:

   - tick **Test mode** to use Sandbox;
   - paste a secret key from HashNut **Developers → API keys** and the signing secret from **Developers → Webhooks**;
   - choose the accepted currencies and enable it.
4. In HashNut **Developers → Webhooks**, set the endpoint to `https://your-billing.example/ipn.php?gateway_id=<ID>`.

#### How a payment works

1. The client opens an invoice and picks HashNut. A HashNut order is created for the invoice total in US dollars; opening the invoice again reuses it while it's open.
2. The client pays in USDT or USDC on the HashNut page.
3. HashNut's signed webhook arrives at `ipn.php`.

   - The invoice is paid only when the HashNut order is paid and its order ID, amount and invoice all match what the gateway stored.
   - A repeated webhook doesn't pay twice.

| What happens | Invoice |
| --- | --- |
| Paid in full | Paid (the payment is added to the client's balance and used for the invoice) |
| Paid part of it | Unpaid until the rest arrives |
| Expired without payment | Unpaid; the client can pay again with a new HashNut order |

### Paymenter

**HashNut for Paymenter** (v0.1.0) lets clients pay invoices in USDT or USDC. The invoice is marked paid when the payment is confirmed.

#### Requirements

- Paymenter 1.x (tested with 1.6.1).
- Invoices in **USD** or **NGN** (HashNut's Nigerian market rate). Paymenter has no exchange rates, so other currencies show a message in the payment dialog.

#### Install and connect

1. Download `hashnut-paymenter-0.1.0.zip` from **Apps → Paymenter** and copy `extensions/Gateways/HashNut` into your Paymenter `extensions/Gateways/` folder.
2. In the Paymenter admin, open **Extensions → Gateways → New** and choose **HashNut (USDT / USDC)**. Then:

   - tick **Sandbox** for test networks;
   - paste a secret key from HashNut **Developers → API keys** and the signing secret from **Developers → Webhooks**;
   - save.
3. In HashNut **Developers → Webhooks**, set the endpoint to `https://your-paymenter.example/extensions/gateways/hashnut/webhook`.

#### How a payment works

1. The client clicks **Pay Now** on an invoice and picks HashNut. A HashNut order is created for the amount due in US dollars and reused while it's open.
2. The client pays in USDT or USDC on the HashNut page. If they leave without paying, the invoice keeps its **Pay Now** button.
3. HashNut's signed webhook arrives.

   - It adds the payment only when the HashNut order is paid and its order ID, amount and invoice all match what the gateway stored.
   - A repeated webhook doesn't add it twice.

---

## Donations and memberships
URL: https://business.hashnut.com/docs/donations-memberships

WordPress plugins for **GiveWP** and **Paid Memberships Pro**. Donors and members pay in USDT or USDC on the HashNut page, and the donation or membership updates when the payment is confirmed.

Setup is the same four steps for every platform — see [Plugins and platforms](https://business.hashnut.com/docs/plugins#set-up). Each section below covers only what's specific to that plugin.

- **Recurring payments:** crypto can't be charged automatically. GiveWP takes one-time donations only. Paid Memberships Pro renews by invoice with a payment link (see [Renewals](https://business.hashnut.com/docs/donations-memberships#pmpro-renewals)).
- **Refunds:** send the money back from your wallet and record it in HashNut — see [Refunds](https://business.hashnut.com/docs/refunds#in-your-platform).

### GiveWP

**HashNut Crypto for GiveWP** (v0.1.1) adds “Crypto (USDT / USDC)” to your donation forms. Donors pay on the HashNut page; the donation completes when the payment is confirmed.

#### Requirements

- WordPress 6.7+, PHP 7.4+, GiveWP 3.x or 4.x (tested with 4.21 on WordPress 7.2). Works with visual-builder forms and option-based forms.
- Currency **USD**, or **NGN** (converted with HashNut's Nigerian market rate). Other currencies show an error at the payment step.

#### Set up

Open **Apps → GiveWP → Set up** and go through its [four setup steps](https://business.hashnut.com/docs/plugins#set-up). The last one gives you the plugin ZIP.

- GiveWP's **test mode** uses your Sandbox keys.
- HashNut adds the webhook endpoint `https://your-site.example/wp-json/hashnut/v1/webhook`.

Then, in WordPress:

1. Upload the ZIP in **Plugins → Add New → Upload Plugin** and activate it.
2. In **Donations → Settings → Payment Gateways**, enable **HashNut (USDT / USDC)** (for visual-builder forms and for option-based forms), then paste the key and secret under **HashNut** and save.
3. Click **Check connection** in HashNut.

#### How a donation works

1. The donor picks or types an amount and chooses **Crypto (USDT / USDC)**. GiveWP records a pending donation and HashNut creates an order for that amount in US dollars.
2. The donor pays in USDT or USDC on the HashNut page.
3. HashNut sends a signed webhook.

   - The donation completes only when the HashNut order is paid and its order ID, amount and donation ID all match.
   - If the webhook is late, the plugin checks HashNut when the donor comes back.

| What happens | Donation |
| --- | --- |
| Paid in full | Complete, with a note: amount, network, transaction |
| Paid part of it | Stays pending, with a note saying how much is still due |
| Expired or canceled without payment | Abandoned |

### Paid Memberships Pro

**HashNut Crypto for Paid Memberships Pro** (v0.1.2) lets members pay for a level in USDT or USDC. Renewals are invoices with a payment link.

#### Requirements

- WordPress 6.7+, PHP 7.4+, Paid Memberships Pro 3.x (tested with 3.9.4 on WordPress 7.2).
- Currency **USD**, or **NGN** (converted with HashNut's Nigerian market rate).
- WordPress cron running (for renewal invoices).

#### Set up

Open **Apps → Paid Memberships Pro → Set up** and go through its [four setup steps](https://business.hashnut.com/docs/plugins#set-up). The last one gives you the plugin ZIP.

- PMPro's **Gateway environment** Sandbox/Testing uses your Sandbox keys.
- HashNut adds the webhook endpoint `https://your-site.example/wp-json/hashnut/v1/webhook`.

Then, in WordPress:

1. Upload the ZIP in **Plugins → Add New → Upload Plugin** and activate it.
2. In **Memberships → Settings → Payment Gateway**, choose **HashNut (USDT / USDC)**, click **Edit**, paste the key and secret, and save.
3. Click **Check connection** in HashNut.

#### Checkout

1. The member fills in the checkout form and clicks **Submit and Check Out**. PMPro saves the order as waiting for payment and the member goes to the HashNut page.
2. HashNut confirms the payment (signed webhook, or a check when the member comes back). The plugin then completes the checkout:

   - the order is marked paid and the level starts;
   - it only does that when the HashNut order ID, amount and PMPro order all match.
3. If the HashNut order expires without payment, the PMPro order is marked as failed and no level is given.

#### Renewals

Recurring levels renew by invoice:

1. A recurring level paid with HashNut ends one billing cycle after checkout (for a monthly level, one month later).
2. Seven days before the end date, the plugin creates a renewal order (pending) and emails the member a payment link on your site. The link also appears on the member's account page.
3. Opening the link creates a fresh HashNut payment page. When it's paid, the membership moves on one billing cycle from the old end date.
4. Not paid by the end date: PMPro ends the membership as usual. Paying the invoice later gives the level back for one cycle.

One-time levels and levels with their own expiration work as usual.

---

## n8n nodes
URL: https://business.hashnut.com/docs/n8n

**n8n-nodes-hashnut** (v${__HN_APPS__.n8n}) adds two nodes to n8n: **HashNut Trigger** starts a workflow when a payment arrives, and **HashNut** creates orders and payment links.

### Requirements

- Self-hosted n8n (tested with n8n 3.5.6). n8n Cloud only offers verified community nodes, and this one isn't verified yet.
- A HashNut account with a receiving address on at least one network.

### Install

1. **Set up your checkout first.** Set up **Payments › Checkout** (step 1 of [the common setup](https://business.hashnut.com/docs/plugins#set-up)): the coins, networks and ways to pay buyers see. The nodes follow it.
2. **Install the nodes.** Download `n8n-nodes-hashnut-0.1.0.tgz` from **Apps → n8n**, run `npm install ./n8n-nodes-hashnut-0.1.0.tgz` in `~/.n8n/nodes`, and restart n8n.
3. **Create a HashNut API credential.** It needs:

   - a secret key from HashNut **Developers → API keys**;
   - the signing secret of the endpoint you add below (**Developers → Webhooks**).

   Sandbox keys (`sk_test_…`) use test networks. n8n tests the key when you save.

### Start a workflow when a payment arrives

1. **Pick the events.** Add **HashNut Trigger** and pick the events: **Order Paid**, **Order Underpaid**, **Order Expired**, **Unmatched Payment** (money no order could claim) and others.
2. **Connect it to HashNut.** Publish the workflow, then add the node's **Production URL** as an endpoint in HashNut **Developers → Webhooks**.
3. **Add the next steps.** Add what should happen next, such as a message to your team or a row in a spreadsheet.

The trigger checks every event's signature and refuses anything unsigned, signed with another secret, or more than five minutes old.

If HashNut delivers the same event again, the workflow doesn't run a second time.

Each item has `event_id`, `type`, `created` and `object`: the order or unmatched payment, with the same fields as the [API](https://business.hashnut.com/docs/api-orders).

A store plugin's endpoint keeps working: each environment can have up to 5 endpoints, and each gets every event.

### Create orders and payment links

| Operation | What you get |
| --- | --- |
| Order → Create | A new order for an amount in USD. Send the buyer to `url`. Optional description, your own order ID, metadata, redirect and cancel URLs, expiry, and an idempotency key so a retry doesn't create a second order. |
| Order → Get | One order by its ID (`ord_…`). |
| Order → Get Many | Recent orders, one item each, optionally only one status. |
| Payment Link → Create | A reusable link with one or more items. |
| Unmatched Payment → Get Many | Payments waiting for your review. |

### Renewals

Crypto can't be charged automatically. For subscriptions, schedule a workflow that creates an order or payment link before the due date and sends it to the customer.
