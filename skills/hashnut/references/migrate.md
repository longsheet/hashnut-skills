# Moving from Coinbase Commerce, 188Pay or Token188

From the HashNut docs (https://business.hashnut.com/docs). Generated from the docs source; don't edit by hand.

## Migrate from Coinbase Commerce
URL: https://business.hashnut.com/docs/coinbase-commerce

Move a WooCommerce store, a WHMCS install, an Xboard / V2Board panel or your own code from Coinbase Commerce to HashNut. This page covers only the paths we have tested, and says how each was tested.

> Coinbase Commerce shut down on March 31, 2026 for merchants outside the United States and Singapore. Merchants in those two countries were offered Coinbase Business, which is a custodial service.

### Before you start

1. **Add receiving addresses.** Create a HashNut account and add receiving addresses: wallets you control, on the networks you want to accept. In Production, addresses must be verified before use.
2. **Start in Sandbox.** Do everything in [Sandbox](https://business.hashnut.com/docs/sandbox-and-production) first, with free test tokens. Switch to Production only after a test order works.
3. **Old orders stay put.** Past Coinbase Commerce orders stay as they are in your store. Nothing moves to HashNut.

### WooCommerce

**How it was tested:** the [HashNut WooCommerce plugin](https://business.hashnut.com/docs/online-stores#woocommerce) was tested end to end on real WooCommerce installs with test tokens.

It supports stores priced in **USD**, **NGN** or most other currencies (see [Supported currencies](https://business.hashnut.com/docs/online-stores#woocommerce-supported-currencies)).

1. **Turn off Coinbase Commerce.** In WordPress, open **Plugins** and deactivate the Coinbase Commerce plugin.
2. **Set up WooCommerce in HashNut.** Open **Apps → WooCommerce → Set up**. Choose currencies and networks, choose **Sandbox**, and enter your store address. Copy the secret key (shown once) and the webhook signing secret.
3. **Install the plugin.** Download it from the last setup step. In WordPress, go to **Plugins → Add New → Upload Plugin** and activate it.
4. **Fill in the plugin.** In **WooCommerce → Settings → Payments → HashNut Crypto**, choose Sandbox, paste the key and signing secret, and save. Back in HashNut, click **Check connection**.
5. **Test.** Place a test order and pay it with test tokens. The order should move to **Processing**.
6. **Go live.** Run the setup again and choose **Production**. Paste the Production key and signing secret into the plugin.

Old orders paid through Coinbase Commerce keep their status and notes. HashNut doesn't change them.

### WHMCS

> **Beta.** The [HashNut WHMCS module](https://business.hashnut.com/docs/hosting-billing#whmcs) has been tested only against a simulated WHMCS, not a real WHMCS install. Test it in Sandbox on your own install before you take real payments.

1. **Upload the module.** Download `hashnut-whmcs-0.1.1.zip` from **Apps → WHMCS** and upload its files to your WHMCS root folder.
2. **Activate it.** In **System Settings → Payment Gateways**, activate **HashNut (USDT / USDC)** and tick **Sandbox mode**. Paste a Sandbox secret key.
3. **Add the webhook.** In HashNut **Developers → Webhooks**, set the URL to `https://your-whmcs.example/modules/gateways/callback/hashnut.php` and paste the signing secret into the module.
4. **Test.** Pay a test invoice with test tokens. Check that it's marked paid.
5. **Go live.** Add the Production key and signing secret, untick **Sandbox mode**, then deactivate the Coinbase Commerce gateway.

Check unpaid invoices that still use Coinbase Commerce as the payment method and switch them to HashNut. Full setup details are on the [WHMCS module](https://business.hashnut.com/docs/hosting-billing#whmcs) page.

### Xboard and V2Board

HashNut has an [Epay (易支付) compatible API](https://business.hashnut.com/docs/epay).

**How it was tested:** end to end with Xboard's built-in EPay payment method: order, HashNut payment page, payment, callback, plan activated.

V2Board uses the same Epay protocol but hasn't been tested yet.

1. **Turn on the compatible API.**

   - In HashNut, open **Apps → Epay / Epusdt compatible API**.
   - Choose the currency your panel prices in (US dollars, or Chinese yuan with your rate).
   - Tick the two boxes and click **Turn on**.
   - Copy the **pid** and the **key** (shown once). Start in Sandbox.
2. **Add the payment method.** In Xboard, add a payment method with interface **EPay** and fill it in as in the table below. Turn it on.
3. **Check the site URL.** Make sure the panel's site URL is a public address. HashNut sends the callback there.
4. **Test, then go live.** Place a test order and pay it with test tokens. When the order completes, switch to your Production pid and key (Sandbox and Production each have their own).
5. **Turn off the Coinbase Commerce payment method.**

| Xboard field | Value |
| --- | --- |
| Display name | `USDT / USDC` |
| Gateway URL | `https://pay.hashnut.com/epay` (no trailing slash; Xboard adds `/submit.php`) |
| Merchant ID | Your pid |
| Key | Your key |

### Anything else: use the API

If you called Coinbase Commerce from your own code, rebuild the integration on [API orders](https://business.hashnut.com/docs/api-orders) and [webhooks](https://business.hashnut.com/docs/webhooks).

The concepts are similar; the fields, event names and signature format are not. Don't expect a drop-in replacement.

| Coinbase Commerce | HashNut |
| --- | --- |
| Charge | Order: `POST /v1/orders` with `amount` in USD, `merchant_order_id` and `metadata` |
| Hosted checkout page | The order's `url`, a HashNut payment page |
| Reusable checkout | [Payment link](https://business.hashnut.com/docs/payment-links) |
| Webhook shared secret | Webhook signing secret (`whsec_…`); verify the `HashNut-Signature` header |
| Fulfil when the charge is confirmed | Fulfil on `order.paid`, after reading the order back with `GET /v1/orders/{id}` |

### What's different

- **Non-custodial.** Payments go straight to the wallets you paste in. There's no HashNut balance to withdraw.
- **USDT and USDC only.** Networks: Ethereum, Polygon, BNB Chain, Tron (USDT only) and Solana. See [Supported networks and assets](https://business.hashnut.com/docs/networks).
- **Amounts are in US dollars.** Buyers pay the same amount in USDT or USDC. If you price in another currency, convert before creating the order.
- **Refunds come from your wallet.** You send the money back yourself; HashNut records and checks it. See [Refunds](https://business.hashnut.com/docs/refunds).

---

## Move from 188Pay or Token188
URL: https://business.hashnut.com/docs/from-188pay

188Pay uses the same Epay protocol, so most systems only need three changes. Callback addresses stay the same.

### Switch over

1. **In HashNut.**

   - Add receiving addresses and set up **Payments › Checkout**.
   - Turn on the compatible API (pick CNY and your rate if your prices are in yuan, see [Amounts](https://business.hashnut.com/docs/epay#amounts)).
   - Test one order in **Sandbox** first (Sandbox pids start with 9).
2. **In your system.** Change three settings:

   - Gateway: `https://api2.188pay.top` → `https://pay.hashnut.com/epay/` (systems that want the full URL: `https://pay.hashnut.com/epay/submit.php`).
   - Merchant ID → your HashNut pid.
   - Key → your HashNut key.

   Sign type stays MD5.
3. **Rename the payment method.** Change the name buyers see to **USDT / USDC**.

   - Many Epay plugins hard-code the type as “alipay”.
   - HashNut accepts any type and always opens the HashNut payment page, so the old name would mislead buyers.
4. **Using 188Pay's own plugin?** `Token188.php` and similar plugins speak Epay too. Either switch to your system's built-in Epay method (recommended), or point the plugin at the HashNut gateway.
5. **On switch-over day.** Let open 188Pay orders finish or expire before you turn 188Pay off.

### Where to change it

| System | Where | Tested |
| --- | --- | --- |
| Dujiao-Next | Payment channels → Epay, version v1, interaction: redirect | Yes (v1.6.1) |
| Dujiaoka 2.x | Payment config → Epay: merchant KEY = `https://pay.hashnut.com/epay/submit.php`, merchant secret = your key | Yes |
| Xboard | Payment config → EPay | Yes |
| V2Board, SSPanel-UIM, ZFAKA | Built-in Epay / EPay gateway | Not yet — same protocol |

### Differences

- HashNut takes USDT and USDC only (no TRX, BTC or Alipay).
- It charges a fixed monthly plan instead of a per-payment fee.
- Money still goes straight to your own wallet.

Questions? Telegram [@HashNut](https://t.me/HashNut).

### 中文说明

- **从 188Pay / Token188 迁过来**：

  - 改网关、商户号、密钥三处，回调地址不用改。
  - 面板里给买家看的支付方式名字改成 “USDT / USDC”。
  - 逐个面板的写法见中文教程《从 188Pay（Token188）迁到 HashNut》。
  - 有问题找 Telegram @HashNut。
