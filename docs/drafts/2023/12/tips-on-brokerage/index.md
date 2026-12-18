---
title: Tips on Brokerage
created: '2023-12-25T16:53:44-08:00'
date: '2026-12-18T14:52:04-08:00'
authors:
  - bendu
label: tips-on-brokerage
license: CC-BY-4.0
tags:
  - investment
  - money
  - finance
  - brokerage
---

**Things on this page are fragmentary and immature notes/thoughts of the author. Please read with your own judgement!**

## Brief Summary of Brokerages

1. Charles Schwab is a great choice for individual brokerage account
   without the need of algorithmic trading.

1. Fedelity is a good brokerage for retirement (401K, IRA, etc) accounts.

1. QuantConnect is a good choice for algorithmic trading.

```{list-table}
---
header-rows: 1
---
* - Brokerage
  - Fees
  - Live Online Chat
  - Cash Sweep Program
  - Retirement Accounts
  - Market Analysis & Research Report
  - Algorithmic Trading (API)
  - Algorithmic Trading (Data Quality)
* - Interactive Brokerage
  - Low-High <sup>[1]</sup>
  - 
  - Yes
  - 
  - 
  - Yes
  - High
* - Charles Schwab
  - Low
  - 24/7
  - [Yes](tips-on-charles-schwab-cash-sweep-program)
  - 
  - Great
  - [Yes](tips-on-charles-schwab-trader-apis)
  - 
* - Fidelity
  - Low
  - Yes
  - Yes
  - Yes
  - 
  - No
  - 
* - Vanguard
  - Low
  - No
  - Yes
  - Yes
  - 
  - No
  - 
* - QuantRocket
  - 
  - 
  - 
  - 
  - 
  - Yes
  - 
* - QuantConnect
  - 
  - 
  - 
  - 
  - 
  - Yes
  - 
* - Alpaca
  - Low
  - 
  - No
  - 
  - 
  - Yes
  - Low <sup>[2]</sup>
* - eTrade
  - Low
  - Yes
  - No
  - 
  - 
  - No
  - 
```

\[1\]: Depends on which version of API you use.\
\[2\]: Alpaca allows connecting to other paid high quality data sources,
e.g., \<polygon.io>.

## Transferring Stocks

1. Always back up lot-level cost basis, acquisition dates, and release confirmations before transferring stocks, RSUs, GSUs, or ESPP shares between accounts or brokerages,
   and verify every lot after the transfer settles.
   Lost cost basis during a transfer can lead to severely overpaying capital gains taxes;
   see [](#backup-cost-basis-before-transferring-stocks) in [](#taxes-on-investment-gains) for details.

## References

- [Alpaca Trading vs Interactive Brokers compared](https://brokerchooser.com/compare/alpaca-trading-vs-interactive-brokers)

- [Charles Schwab Pricing](https://www.schwab.com/pricing)

- [5 Best Brokerage Accounts for High Interest Rates on Cash Sweep](https://www.nerdwallet.com/best/investing/brokerage-account-interest-rates)
