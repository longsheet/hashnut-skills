# Epay / Epusdt compatible API

From the HashNut docs (https://business.hashnut.com/docs). Generated from the docs source; don't edit by hand.

## Epay / Epusdt compatible API
URL: https://business.hashnut.com/docs/epay

Connect Sub2API, New API, Xboard, Dujiao-Next and other systems that support Epay (易支付) or Epusdt — no code changes. Add an address, set up Payments › Checkout, then turn it on in Apps.

> **Off by default.** An owner or admin turns it on from **Apps › Epay / Epusdt compatible**.
> 
> - In the first step, they choose the system: Sub2API, New API, Xboard, Dujiao-Next, Epusdt or another Epay system.
> - Before turning it on, they confirm the business operates outside mainland China and agree to the Terms.
> 
> HashNut provides the technology only and never holds funds.

### What it is

Many systems already have “Epay (易支付)” or “Epusdt” built in: **New API**, **Sub2API**, **Xboard / V2Board**, **Dujiao-Next**, card shops and membership sites. Point them at HashNut and they work unchanged.

- Every order becomes a HashNut order, whatever `type` the system sends (alipay, wxpay, usdt…).
- The buyer pays USDT or USDC on the HashNut page.
- The money goes straight to your receiving addresses.

### Turn it on

1. **Add a receiving address.** Add it in **Payments › Receiving addresses**. In Production, verify it.
2. **Set up your checkout.** In **Payments › Checkout**, choose the coins, networks and ways to pay buyers see. Compatible orders use these settings, like API orders.
3. **Turn on the compatible API.**

   - In **Apps**, open your system.
   - Choose how your top-up page sets prices: **US dollars**, or **Chinese yuan** with your rate (see [Amounts](https://business.hashnut.com/docs/epay#amounts)).
   - Tick the two boxes and turn it on.
   - Copy the **key** right away; it's shown once. Your **merchant ID (pid)** stays on the page.
4. **Fill in your system.** Enter the API address, pid and key (table below).
5. **Make a test payment in Sandbox.** Check the amount: your system sends 20, the buyer pays the US dollar value in USDT or USDC, and the user gets the balance you expect. Then do the same in Production.

Sandbox and Production each have their own pid and key.

### What to enter in your system

| System | Setting | Value |
| --- | --- | --- |
| Epay (New API, Xboard, Dujiao-Next, others) | API address / 接口地址 | `https://pay.hashnut.com/epay/` |
|   | Merchant ID / 商户ID (pid) | Your pid (8 digits) |
|   | Key / 商户密钥 | Your key · sign type MD5 |
| Epusdt / BEpusdt plugins | API address | `https://pay.hashnut.com/epusdt/<pid>` |
|   | API token | Your key (same key) |

### Epay V1 endpoints

| Endpoint | What it does |
| --- | --- |
| `submit.php` (GET or POST form) | Redirects the buyer to the HashNut payment page. |
| `mapi.php` (POST) | Creates the order server-side. Returns `{"code":1,"trade_no","payurl","qrcode"}`; `payurl` and `qrcode` are the HashNut payment page. |
| `api.php?act=order` | Order status by `trade_no` or `out_trade_no` (with `pid` and `key`). `status` 1 = paid. |
| `api.php?act=refund` | Not supported — refund from the HashNut dashboard (you send the money back from your own wallet). |

Parameters: `pid`, `type`, `out_trade_no`, `notify_url`, `return_url`, `name`, `money`, optional `param`, `sign`, `sign_type=MD5`.

**Signature:** drop `sign`, `sign_type` and empty values; sort keys (ASCII); join as `k=v&k=v` (raw values); append your key; MD5, lowercase. The `…&key=KEY` variant is accepted too.

### Callbacks

- Sent only after the order is **paid** on-chain (enough confirmations). Unpaid, expired and underpaid orders never call back.
- **Epay:** `GET notify_url?pid&trade_no&out_trade_no&type&name&money&trade_status=TRADE_SUCCESS&param&sign&sign_type`

  - `money` is your original amount, unchanged.
  - Reply with plain text `success`.
- **Epusdt:** `POST` JSON `{trade_id, order_id, amount, actual_amount, token, block_transaction_id, status: 2, signature}`. Reply `ok`.
- Any other reply is retried after about 5 s, 30 s, 2 min, 10 min and 30 min. Check **Recent orders** on your system's page in **Apps**.
- After paying, the buyer goes back to `return_url` with the same signed parameters.

### Safety

- Signature, amount and order number are all checked. A changed amount fails the signature.
- The same `out_trade_no` with the same amount returns the same order; with a different amount it's rejected.
- Always verify the callback signature in your system before crediting the user.
- Production callbacks only go to public `https://` addresses.

### Amounts: price in US dollars or Chinese yuan

HashNut orders are in US dollars; buyers pay the same value in USDT or USDC.

Epay systems send a bare number (`money`) with no currency, so you tell HashNut what that number means. First answer one question: **how does your top-up page set prices?**

|   | Priced in US dollars | Priced in Chinese yuan |
| --- | --- | --- |
| Example | A user enters 10 and expects $10 of balance | A user pays ¥20 and gets ¥20 worth of balance |
| HashNut setting | **US dollars** | **Chinese yuan** + your rate (CNY per US dollar) |
| Your system sends 20 → buyer pays | 20.00 USDT | 20 ÷ rate, e.g. 2.82 USDT at 7.10 |
| Sub2API balance top-up multiplier | **1** | **1 ÷ rate**, 6 decimals: 7.10 → `0.140845`; 6.6667 → `0.15` |

**The rate and the multiplier must match.** If they don't, every top-up is off by the same factor.

- For example, HashNut on **US dollars** with a Sub2API multiplier of 0.15: the user pays 20 USDT and gets $3.
- Starting from a multiplier you already use? The rate is 1 ÷ multiplier: 0.15 → 6.6667.

Good to know:

- HashNut rounds to the cent (72.00 CNY at 7.20 → US$10.00).
- Change the rate any time; it applies to new orders.
- Callbacks always send back your original `money`.
- There's no automatic recurring charge — renewals are new orders.

### New API and Sub2API

Both were tested end to end:

- The normal flow: a real top-up, the HashNut payment page, payment, callback and credit.
- Problem cases: forged callbacks, changed amounts, replays, underpayment, expiry and a host that was offline for a while.

| System | Where | What to fill in |
| --- | --- | --- |
| New API | System settings → Billing & payment → Payment gateway → Epay | Epay endpoint `https://pay.hashnut.com/epay/`, merchant ID = pid, key = key, sign type MD5. Its “Price” is how much one dollar of quota costs in the currency you chose: 1 if HashNut is on US dollars, your rate if HashNut is on Chinese yuan. Optional: add a payment method named **USDT / USDC** (any type, e.g. `usdt`). |
| Sub2API | System settings → Payment settings | See [Sub2API settings](https://business.hashnut.com/docs/epay#sub2api) below. |
| One API | — | **Not supported directly.** One API (tested: justsong/one-api v0.6.11) has no Epay or online payment — only redemption codes and a “top-up link” to an outside shop. Sell One API redemption codes in a Dujiao-Next store connected to HashNut, and set One API's top-up link to that store. Or move to New API, which has Epay built in. |

### Sub2API settings

Tested on Sub2API 0.2.29. In **System settings → Payment settings**:

| Sub2API setting | What to set |
| --- | --- |
| Enable payment / 启用支付 | On |
| Balance top-up multiplier / 余额充值倍率 | Priced in US dollars: **1**. Priced in yuan: **1 ÷ your HashNut rate** (7.10 → 0.140845). See [Amounts](https://business.hashnut.com/docs/epay#amounts). |
| Alipay force QR code / 支付宝强制二维码支付 | **Off.** When on, phones get a QR code that says “scan with Alipay” instead of opening the payment page. |
| Alipay mobile face-to-face / 支付宝移动端当面付唤起 | **Off.** It's for Sub2API's own Alipay integration and does nothing useful here. |
| Enabled providers / 启用的服务商 | Turn on **EasyPay / 易支付**. |
| Help text / 帮助文本 | Say that the button opens a USDT / USDC payment (sample below). |

Then **Provider management → Add provider**, type **EasyPay / 易支付**:

| Field | Value |
| --- | --- |
| Provider name / 服务商名称 | **HashNut** (shown in your admin list and orders) |
| Payment mode / 支付模式 | **Popup / 弹窗** (redirect), not **QR code / 二维码** |
| Supported methods / 支持的支付方式 | Alipay / 支付宝 (that's the button buyers click; the name is fixed in Sub2API) |
| PID / PKey | Your HashNut pid and key |
| API base / API 基础地址 | `https://pay.hashnut.com/epay` |
| Async notify / 异步通知地址 | Your own site, `https://`: `https://your-site.com` (Sub2API adds `/api/v1/payment/webhook/easypay`) |
| Sync return / 同步跳转地址 | Your own site, `https://`: `https://your-site.com` (Sub2API adds `/payment/result`) |

#### Why popup, not QR code

In QR code mode a computer shows a QR code with “open Alipay and scan”. A buyer who scans it with Alipay opens a USDT payment inside Alipay, where no wallet works.

HashNut now shows only “Open this page in your browser or wallet app” there, but popup mode avoids the detour: it opens the HashNut payment page directly, on computers and phones.

#### Behind Cloudflare?

Let `/api/v1/payment/webhook/easypay` through without a challenge (WAF skip rule), or HashNut's callback is blocked and top-ups aren't credited.

Sub2API checks every callback with HashNut before crediting; that works out of the box.

#### The ¥ sign

Sub2API's Epay doesn't send a currency, and its top-up page always shows ¥ (upstream issues #5219 and #7087).

If you price in US dollars, the ¥ is only a label: the buyer pays the USDT amount on the HashNut page.

Sample help text:

```
点“支付宝”会打开 HashNut 的 USDT / USDC 付款页，请在浏览器或钱包 App 里付款，不是支付宝付款。
Clicking “Alipay” opens HashNut's USDT / USDC payment page. Pay in your browser or wallet app — this is not an Alipay payment.
```

### Moving from another gateway

Coming from 188Pay or Token188? Most systems only need three changes — see [From 188Pay / Token188](https://business.hashnut.com/docs/from-188pay).

### 中文说明

- **默认关闭。**

  - owner / admin 在 **Apps** 里打开自己的系统（Sub2API、New API、Xboard、独角数卡、Epusdt 或其它易支付系统）。
  - 勾选“我的业务在中国大陆以外运营”和同意服务条款后自己打开，系统记下时间和账户。
- HashNut 只提供技术服务，不碰资金，钱直接到你自己的地址。
- **易支付**：接口地址填 `https://pay.hashnut.com/epay/`，商户ID 填 pid，商户密钥填 key，签名方式 MD5。**任何支付类型（type）都可以**，买家在 HashNut 收银台选 USDT / USDC 和网络。
- **Epusdt / BEpusdt 插件**：API 地址填 `https://pay.hashnut.com/epusdt/你的pid`，API Token 填同一个 key。
- **顺序**：

  1. 先加收款地址（Production 要验证）。
  2. 在 **Payments › Checkout** 设好买家能用的币、网络、付款方式。
  3. 在 Apps 里打开你的系统、打开兼容接口拿 pid / key。
  4. 在系统里填。
  5. 先在 Sandbox 测一笔、核对金额，再切 Production。
- **金额先看充值页按什么定价**：

  - 按**美元**定价（用户输 10 想要 $10，最常见）→ HashNut 选“美元”，Sub2API 余额充值倍率填 **1**。
  - 按**人民币**定价 → HashNut 选“人民币”并填汇率（1 美元 = 多少元），Sub2API 倍率填 **1 ÷ 汇率**（6 位小数：7.10 → 0.140845，6.6667 → 0.15）。
  - 两边不对应，每一笔都会多收或少给（例：HashNut 选美元、倍率 0.15 → 用户付 20 USDT 只到账 $3）。
  - 回调里 money 原样返回。
- **回调**：只在链上确认付清后才发。

  - 易支付 GET、回 `success`。
  - Epusdt POST JSON、回 `ok`。
  - 没回对会按 5 秒、30 秒、2 分钟、10 分钟、30 分钟重试。
- **退款**：兼容接口不支持退款，请在 HashNut 后台登记（用你自己的钱包转回买家）。
- Sandbox（测试网）和 Production（主网）各有一套 pid / key，先在 Sandbox 跑通再切 Production。
- **New API**（已实测）：在“支付网关 → Epay”填地址、pid、key。“价格”和 HashNut 汇率一致。可以加一个叫 “USDT / USDC” 的付款方式。
- **Sub2API**（0.2.29 已实测）：在“系统设置 → 支付设置”：

  - 启用的服务商勾**易支付**。
  - **支付宝强制二维码支付、支付宝移动端当面付唤起两个都关**。
  - 余额充值倍率按上面“金额”一条填。
  - 服务商管理 → 添加服务商 → 易支付：

    - 服务商名称 HashNut。
    - 支付模式选**弹窗**（不要选二维码，二维码会让买家用支付宝扫）。
    - PID、PKey。
    - API 基础地址 `https://pay.hashnut.com/epay`。
    - 异步通知地址、同步跳转地址填你自己站点的 https 域名。
  - 在 Cloudflare 后面要放行 `/api/v1/payment/webhook/easypay`。
  - 买家看到的按钮名固定是“支付宝”，充值页的 ¥ 也是它写死的（上游 issue #5219 / #7087）。请在帮助文本里写明“会打开 USDT / USDC 付款页，请在浏览器或钱包里付款”。
  - Sub2API 入账前会向 HashNut 查单核对，不用另外设置。
- **One API**（实测 justsong/one-api v0.6.11）：**不能直接接**——它没有易支付、也没有在线支付，只有“兑换码”和一个跳到外部商店的“充值链接”。两种办法：

  - 在接了 HashNut 的独角数卡里卖 One API 兑换码，把 One API 的充值链接指向这个商店。
  - 或者换成自带易支付的 New API。
- **从 188Pay / Token188 迁过来**：见 [From 188Pay / Token188](https://business.hashnut.com/docs/from-188pay#zh)（改网关、商户号、密钥三处，回调地址不用改）。
