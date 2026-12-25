# Networks, currencies and exact amounts

From the HashNut docs (https://business.hashnut.com/docs). Generated from the docs source; don't edit by hand.

## Supported networks and assets
URL: https://business.hashnut.com/docs/networks

Use the **Network ID** in the API. Amounts in the API are always USD; you never convert to token base units.

### Production

| Network | Network ID | Chain ID | Asset | Decimals | Fee coin | Token contract / mint |
| --- | --- | --- | --- | --- | --- | --- |
| Ethereum | `ethereum` | 1 | USDC | 6 | ETH | `0xa0b86991c6218b36c1d19d4a2e9eb0ce3606eb48` |
| Ethereum | `ethereum` | 1 | USDT | 6 | ETH | `0xdac17f958d2ee523a2206206994597c13d831ec7` |
| Polygon | `polygon` | 137 | USDC | 6 | POL | `0x3c499c542cef5e3811e1192ce70d8cc03d5c3359` |
| Polygon | `polygon` | 137 | USDT | 6 | POL | `0xc2132d05d31c914a87c6611c10748aeb04b58e8f` |
| BNB Chain | `bsc` | 56 | USDT | 18 | BNB | `0x55d398326f99059ff775485246999027b3197955` |
| BNB Chain | `bsc` | 56 | USDC | 18 | BNB | `0x8ac76a51cc950d9822d68b83fe1ad97b32cd580d` |
| Tron | `tron` | — | USDT | 6 | TRX | `TR7NHqjeKQxGTCi8q8ZY4pL8otSzgjLj6t` |
| Solana | `solana` | — | USDC | 6 | SOL | `EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v` |
| Solana | `solana` | — | USDT | 6 | SOL | `Es9vMFrzaCERmJfrF4H2FYD4KCoNkY11McCe8BenwNYB` |

### Sandbox

| Network | Network ID | Chain ID | Asset | Decimals | Fee coin | Token contract / mint |
| --- | --- | --- | --- | --- | --- | --- |
| Ethereum Sepolia | `ethereum-sepolia` | 11155111 | USDC | 6 | ETH | `0x1c7D4B196Cb0C7B01d743Fbc6116a902379C7238` |
| Ethereum Sepolia | `ethereum-sepolia` | 11155111 | USDT | 6 | ETH | `0xaA8E23Fb1079EA71e0a56F48a2aA51851D8433D0` |
| Polygon Amoy | `polygon-amoy` | 80002 | USDC | 6 | POL | `0x41E94Eb019C0762f9Bfcf9Fb1E58725BfB0e7582` |
| BNB Smart Chain Testnet | `bsc-testnet` | 97 | USDT | 18 | tBNB | `0x337610d27c682E347C9cD60BD4b3b107C9d34dDd` |
| BNB Smart Chain Testnet | `bsc-testnet` | 97 | USDC | 18 | tBNB | `0x64544969ed7EBf5f083679233325356EbE738930` |
| Tron Nile Testnet | `tron-nile` | — | USDT | 6 | TRX | `TXYZopYRdj2D9XRtbG411XZZ3kM5VkAeBf` |
| Solana Devnet | `solana-devnet` | — | USDC | 6 | SOL | `4zMMC9srt5Ri5X14GAgXhaHii3GnPAEERYPJgZJDncDU` |

### Notes

- **One EVM address** receives on Ethereum, Polygon and BNB Chain (choose which under **Use on**).
- Tron and Solana need their own addresses.
- One address receives both USDT and USDC on its network.
- **Tron accepts USDT only.** Circle no longer issues USDC on Tron.
- BNB Chain tokens are Binance-Peg USDT/USDC with 18 decimals. Polygon USDT may appear in wallets as **USDT0**; Polygon USDC is native USDC.
- Sepolia USDT is the Aave test token above; other test tokens named USDT won't count.
- Buyers pay the network fee in the fee coin from their own wallet.
- Only these tokens are tracked. Native coins (ETH, TRX, SOL…) and other tokens sent to your addresses are ignored.
- Never send funds to a token contract or mint address.

### Wallets

| Networks | Wallets on the checkout |
| --- | --- |
| Ethereum, Polygon, BNB Chain | MetaMask, Coinbase Wallet, Trust Wallet, Phantom, and WalletConnect for mobile wallets. Smart-contract wallets (for example Safe) and MPC wallets work too. |
| Tron | TronLink |
| Solana | Phantom |

Any wallet or exchange can pay with **QR code / copy address**.

### How long confirmation takes

An order becomes `paid` after the transfer is final on its network. Typical times after the transfer is sent:

- Solana, BNB Chain and Polygon: a few seconds.
- Tron: about a minute.
- Ethereum: a few minutes.

Exchange withdrawals add the exchange's own processing time.

---

## Exact amounts
URL: https://business.hashnut.com/docs/exact-amounts

When buyers who pay by QR code or by copying the address share a receiving address, HashNut asks each one to send a slightly different amount, so every payment lands on the right order.

### How it works

- When a buyer shares a receiving address with other buyers (with one address per network, that's every buyer who pays by QR code), the checkout shows an exact amount with a few extra digits, for example **25.0037 USDT** instead of 25.00. Buyers copy it and send it in one transfer.
- The extra digits are at most a few cents, are added on top of your price and go to your wallet with the payment.
- Wallet payments (the buyer connects a wallet on the checkout) always use the order amount. Exact amounts only apply when a buyer pays by QR code or copies the address.
- Your price, receipts and order totals keep the original amount.

### Turn it on or off

Go to **Settings → Payments → Exact-amount payments**. Sandbox and Production have separate switches. Only the account owner can change them, and every change is emailed to the owners.

### If a buyer sends a different amount

Ask buyers to send exactly the amount shown. If a payment doesn't match, it appears in [Unclaimed](https://business.hashnut.com/docs/unclaimed) so you can match it to the right order, accept it or refund it. Nothing is lost.

Buyers see it straight away. The checkout of each order the payment could belong to (up to three) shows:

*“We received a payment of 25.00 USDC that doesn't match an order exactly. If you sent it, please don't pay again — the merchant will confirm it. If you haven't paid yet, send the exact amount below.”*

- Buyers who haven't paid can still pay.
- Only the amount is shown — never other orders, addresses or transaction hashes.
- The note goes away once the payment is added to an order or you've dealt with it in Unclaimed.

### Missed digits or a different amount

If a buyer leaves off the extra digits (sends 25.00 for a 25.0037 order) or sends another amount, the payment goes to [Unclaimed](https://business.hashnut.com/docs/unclaimed) as **Needs your confirmation**.

- We suggest the order it belongs to: the one whose buyer entered this transaction on the checkout, otherwise the unpaid order closest in amount. Click **Match to** that order and confirm.
- When two unpaid orders are equally close, both are listed and you pick one.
- Less than 0.01 off counts as paid. If more is missing (for example an exchange took a fee), you can still mark the order as paid.

**To avoid it,** add more receiving addresses. When a buyer gets an address of their own, they pay the plain price with no extra digits.

> **For developers.** When exact amounts are on for your account, API orders include a few extra fields and there's one more webhook event. Sign in to the dashboard and they're listed on this page and in [API orders](https://business.hashnut.com/docs/api-orders).
