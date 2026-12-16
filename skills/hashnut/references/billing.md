# HashNut plans and billing

From the HashNut docs (https://business.hashnut.com/docs). Generated from the docs source; don't edit by hand.

## Plans and billing
URL: https://business.hashnut.com/docs/billing

You keep 100% of every payment. HashNut charges a monthly plan based on your Production volume — Free covers $1,000 a month.

Every plan takes every kind of payment. Plans differ in how much you can take in Production each month, how many business accounts and team members you get, and support.

**Sandbox is free and unlimited.** Only Production payments count toward your plan.

### Plans

| Plan | Monthly volume | Price | Business accounts | Team members |
| --- | --- | --- | --- | --- |
| Free | $1,000 | $0 | 1 | 1 |
| Starter | $10,000 or $25,000 | $19 or $39 a month | 2 | 3 |
| Growth | $50,000 or $100,000 | $49 or $89 a month | 3 | 10 |
| Pro | $200,000 or $500,000 | $129 or $279 a month | 3 | 50 |

Paying yearly saves 20%. Your volume still resets every month.

**Welcome credit.** Your first business account gets an extra $5,000 of Production volume each month for its first 60 days.

### What counts as volume

The US dollar price of each Production order that's paid, in the month it was paid. The few extra digits added for exact amounts don't count. Sandbox payments don't count.

### When you go over

1. **Payments keep going.** You can go 20% over your plan without anything changing.
2. **Then it depends on your setting** (Billing › If you go over):

   - **Move me up** (paid plans):

     - We charge 0.5% of the volume above your plan, never more than the price difference to the next plan.
     - When the charge reaches that, we move you to the next plan for the rest of the month instead.
     - We use your balance first, then your card. If neither can pay, it works like *Pause payments* until you pay the invoice.
   - **Pause payments** (and the Free plan):

     - At 120% of your plan, new Production payments pause until the next month or until you upgrade.
     - Payments already in progress still complete.
     - Sandbox keeps working.
3. **On the largest plan** ($500,000), volume above it is charged at 0.056% at the end of the month.

### Usage alerts

We email the account owner at **50%**, **75%** and **100%** of your monthly volume, and when Production payments pause. You can turn off the 50% and 75% emails in Settings › Notifications.

### Changing your plan

- **Upgrades** start right away. You pay the difference for the rest of the current period. If we already moved you up this period, what you paid for that counts too.
- **Downgrades** and switching between monthly and yearly start at your next renewal. Nothing is charged or refunded today. On a yearly plan you can upgrade right away to a larger yearly plan.
- **Cancelling** keeps your plan until the end of the period, then you move to Free.

### Paying

Pay by card, or with USDT or USDC. Cards renew automatically.

- If a renewal payment fails, we try again on days 1, 3 and 5 and email you each time. Your plan keeps working for 7 days.
- If you pay a renewal invoice early, your plan and this month's volume stay as they are until the renewal date.

You can also keep a balance in USDT or USDC, which we use before your card.

- If a top-up is refunded or lost in a card dispute, we take it off your balance.
- If it was already spent, Billing shows what you owe, and your next top-up pays that first.

On the card page you can see and pay the price in your own currency where Stripe supports it. Renewals are charged in US dollars; your bank converts.

### Invoices and refunds

- Every payment has an invoice under Billing › Payment and invoices, with your billing details on it.
- Invoice numbers look like `HN-K7F3QA-0003`: a code that stays the same for your account, then the invoice count.
- To ask for a refund, use Billing › Request a refund and we'll get back to you.

If an invoice gets paid twice (for example by card and with crypto), we keep the first payment for the invoice, add the second to your balance and email you. Ask us if you'd rather have it refunded.

---

## Fee calculator
URL: https://business.hashnut.com/docs/fee-calculator

Enter how much you take in payments each month to see what each HashNut plan would cost, next to a gateway that charges per payment.

### How it's worked out

- Each plan includes a monthly volume of Production payments for a fixed monthly fee. Sandbox is free and unlimited.
- Above the included volume, HashNut charges 0.5% of the extra, but never more than the difference to the next plan. When it reaches that, you move up to the next plan for the rest of the month.
- On the largest plan, volume above it is charged at 0.056%, settled at the end of the month.
- This assumes the default **Move me to the next plan** setting under Billing. The welcome credit for new accounts isn't counted. Paying yearly saves 20%.

See [Plans and billing](https://business.hashnut.com/docs/billing) for the full rules.

### Calculator
