# Best Crypto Tax Software: What Actually Matters for Your 1099-DA, and Where Koinly Fits

Most "best crypto tax software" lists compare feature grids and stop there. That's not the decision you're actually making. You're deciding three things: which tool can read your exchanges and wallets without mangling the data, which one fills in the cost basis your broker's Form 1099-DA leaves blank, and which plan size you really need — because the price jumps aren't at features, they're at transaction counts.

I'll walk through Koinly in detail — its plans, its real catches, and the two IRS changes that make 2026 filings different from prior years — and then be straight about when CoinLedger, CoinTracker, Summ, TokenTax, or CoinTracking fits better. If Koinly turns out to be the right pick, there's a link to start for free at the end of the plan table. If something else fits you better, I'll say so plainly.

## Koinly's plans and prices

Koinly charges **one-time per tax year**, not as a subscription. A purchased plan stays valid for 10 years and doesn't auto-renew, which means no surprise renewal bill. Prices below come from Koinly's own pricing page as checked in early December 2026; they can change, so verify at checkout.

| Plan | Price (one-time, per tax year) | Covers | What you get | Buy |
| --- | --- | --- | --- | --- |
| Free | $0 | Up to 10,000 transactions | Portfolio tracking and capital gains preview. No downloadable reports, no cost-analysis tab, no chat support | [Sign up free and preview your gains](https://koinly.io/?via=9706ED40&utm_source=friend) |
| Newbie | $49 | 100 billable transactions | Full tax report for one tax year: Form 8949, Schedule D, Schedule 1 (US), TurboTax and TaxAct exports | [Get the $49 report](https://koinly.io/?via=9706ED40&utm_source=friend) |
| Hodler | $99 | 1,000 billable transactions | Same reporting, larger allowance — the tier most active-but-not-crazy traders need | [Get the $99 report](https://koinly.io/?via=9706ED40&utm_source=friend) |
| Trader | $199 | 3,000 billable transactions | Same reporting, heavy-trader allowance. Above 3,000 you're on custom-quoted plans | [Get the $199 report](https://koinly.io/?via=9706ED40&utm_source=friend) |
| Pro | $299 | 10,000+ billable transactions | Top self-serve tier; additional 1,000-transaction top-up packages above that | [Get the $299 Pro report](https://koinly.io/?via=9706ED40&utm_source=friend) |

There is no unlimited plan. And one rule trips up more buyers than anything else, so it gets its own section.

## The catch most reviews skip: how Koinly counts transactions

Three details determine which plan you actually end up on:

**1. Every deposit, withdrawal, and trade counts.** Self-transfers between your own wallets count toward your limit on Koinly. That matters because CoinLedger, its closest price competitor, excludes self-transfers from its count and deducts micro-payouts up to $25 — so the same portfolio can land one tier cheaper there. Count your transactions the way Koinly counts them before buying anything.

**2. The limit is account-wide, not per-year.** Your purchased plan must cover your account's total transaction history across all years, with a roughly 1,000-transaction allowance for earlier years. You can't buy the $49 Newbie plan for just your small 2026 activity if your account holds 3,000 transactions from previous years. This is the single most common way people end up on a bigger plan than they expected.

**3. The refund is tighter than the pricing page implies.** You get 7 days, and only if you haven't generated a report yet. The pricing page language is friendlier than the Terms of Service, which limit refunds to software defects. Practical translation: import everything, reconcile your transactions, and only pay once the preview looks right — then generate the report when you're committed. Both the free tier and the preview exist precisely so you can do this before paying.

None of these are dealbreakers. They just mean the free tier is not optional — it's the actual evaluation step.

## What changed for 2025 and 2026 returns: 1099-DA and per-wallet cost basis

Two IRS changes make this year's software choice different from last year's.

Since January 1, 2025, brokers issue **Form 1099-DA** reporting gross proceeds on crypto sales. The catch: the form often shows what you sold for but leaves what you paid blank, especially for coins you transferred in from self-custody wallets or other exchanges. The IRS also finalized **Rev. Proc. 2024-28**, which requires cost basis to be tracked wallet by wallet rather than pooled across all your accounts.

This is where tax software earns its price. Crypto tax software doesn't issue the 1099-DA — your exchange does. What it does is reconcile the broker-reported proceeds against your actual cost basis across wallets, so you don't pay tax on phantom gains. Koinly handles this with wallet-based cost tracking on all tiers, including the $49 entry plan, and supports FIFO, LIFO, Optimized HIFO, and specific identification. For US reports, you must upload each 1099-DA you received or mark it "Not received" before the report downloads — the workflow is built around the reconciliation rather than treating the form as an afterthought.

One concrete example of why this matters, using Koinly's own displayed figures: say you sold $1,500 of a coin with a $40 fee, and the purchase record never imported. The software initially shows $1,460 of taxable gain on a zero basis. Once you restore the missing $1,000 purchase record plus a $10 purchase fee, the gain drops to $450. On a portfolio with dozens of missing purchase records, the difference between a clean import and an unreviewed one is easily four figures of tax.

## Where Koinly is genuinely good, and where users hit friction

**Strengths.** Koinly connects to 900+ exchanges and wallets, handles DeFi and NFTs on every paid tier, and produces localized reports for 20+ countries — not just the US. It carries SOC 2 Type 2 and ISO 27001 certifications (company-stated). Exchange connections are read-only; when you create an API key, Koinly itself recommends leaving trading and withdrawal permissions off. One security note from its own documentation: if you sign in with Google, password login is disabled for your account, so enable two-factor authentication on the Google side.

**Friction points reported by users.** Public forum discussions describe recurring struggles: transfer matching that refuses to merge obviously matching transactions even when timestamps and amounts align, cost basis pooled across exchanges in ways that don't match per-wallet tracking, and transfers to unknown wallets being treated as disposals. Staking flows — moving coins to an exchange staking pool, or drawing from one — often need manual transaction-type corrections. The users who report smooth experiences tend to share a habit: they maintain their records through the year rather than reconciling three years of DeFi history at tax time. That's real advice, not a hedge — a tool this deep rewards clean inputs and punishes messy ones with hours of manual fixing.

**Filing handoff.** Koinly exports to TurboTax and TaxAct. It has no dedicated H&R Block export — you type the totals from its IRS report into H&R Block yourself. Two TurboTax-specific warnings worth knowing before you file: TurboTax's PDF upload can randomly drop fields like date sold or cost basis, and it caps this import type at roughly 9,000 transactions. With many trades, the better route is entering summary totals by Form 8949 category and attaching the statement PDF. Each wallet gets its own PDF, and a wallet with more than 900 disposals gets split into parts.

Koinly does not file your return. It produces the reports; you or your accountant do the filing.

## When a different tool is the better answer

Fair comparison means naming the situations where I'd point you elsewhere. No links here — just the differences.

**CoinLedger** matches Koinly's entry pricing ($49 for 100, $99 for 1,000, from $199 for 3,000+) but excludes self-transfers from its transaction count, which can drop you a tier or two. It exports to more filing programs — TurboTax Online and Desktop, TaxAct, H&R Block Desktop, and TaxSlayer — and its dashboard matches each sale against broker-reported 1099-DA figures directly. Its refund window is longer (14 days) but narrower: verified software problems only, no report downloaded. If your volume is mostly self-transfers or you file through H&R Block, CoinLedger is the more practical pick.

**CoinTracker** costs more per transaction ($59 for 100, $199 for 1,000, $499 for 10,000) but offers the longest refund window in the category — 30 days if you haven't downloaded forms — and its per-wallet, per-year cost basis method starts on the $499 Ultra plan, pitched at DeFi, bridges, and liquidity pools. It has the tightest Coinbase integration and a Full Service tier from $3,499. Worth it for heavy DeFi or Coinbase-centric portfolios; overpriced for simple ones.

**Summ** (formerly Crypto Tax Calculator) is the answer at high volume: $499 covers up to 100,000 transactions, the lowest listed price at that count, and it's an official tax partner of both MetaMask and Coinbase. It also counts transactions across all years in one subscription, which matters next.

**Multiple unfiled years change the math.** Koinly prices each tax year separately — three unfiled years at 300 transactions each costs 3 × $99 = $297. Summ's $99 Hobbyist plan or CoinTracking's $169 Pro plan can cover all three years in one purchase because they count transactions across the whole history. If you're behind on filings, check Summ and CoinTracking before buying three Koinly reports.

**TokenTax and CoinTracking** are the full-service routes: CPA and enrolled-agent support, professional reconciliation, and in TokenTax's case prepared returns on its top plan (VIP at $2,999 per its December 2026 pricing; CoinTracking's US return service starts at $1,950). CoinTracking also offers an $899 unlimited tier and 400+ import options — the deepest reporting platform here, if you want tax and portfolio analytics in one place. You pay for that depth with a busier interface.

**European filers** should look at Blockpit (strong for Germany, Austria, Switzerland) and Divly (Nordics, Poland, France — it builds reports around your country's actual forms like Sweden's K4 or Germany's Anlage SO). Koinly covers 20+ countries, but for national-form-specific workflows those two specialize in it.

## The decision, plainly

Koinly is the best crypto tax software for you if you want one tool that handles a multi-exchange, multi-wallet, somewhat-deFi portfolio across 20+ countries; you're filing one or two tax years; your per-year transaction count lands cleanly under 100, 1,000, or 3,000; and you file through TurboTax or TaxAct or hand a report to an accountant. At $49–$299 one-time per year with no auto-renewal, it undercuts CoinTracker at every tier and matches the cheapest competitors' entry pricing.

Look elsewhere if most of your volume is self-transfers (CoinLedger won't bill them), you need H&R Block handoff, your DeFi and bridge activity is heavy (CoinTracker Ultra), you're at 10,000+ transactions or multiple unfiled years (Summ or CoinTracking), or you want a firm to prepare the whole return (TokenTax, CoinTracking).

If that first paragraph described you, the right move is to skip the research loop entirely: 👉 [import your exchanges and wallets into Koinly free](https://koinly.io/?via=9706ED40&utm_source=friend), check which plan your actual transaction count lands on, review the gains preview, and only buy the report once the numbers look right. The free tier holds up to 10,000 transactions, so you lose nothing by checking first — and if the preview shows figures that match your memory of the year, you've found your answer in twenty minutes.

One last habit that saves money regardless of which tool you pick: start the reconciliation in January, not April. Missing purchase records and unmatched transfers are fixable when you're not racing a deadline — and they're the difference between paying tax on real gains and paying tax on ghosts.
