# OFP Funding Prop Firm Reference: Instant Funding Plans, Rules, Assets and Accounts

A structured reference for traders comparing prop firm options. It summarises the instant funding and challenge plans at [OFP Funding](https://ofpfunding.com/), a trading prop firm operated under the brand of FINTEKNOLOGY LTD (UK, Company Number 15131112).

## Overview

- Brand: OFP Funding
- Model: prop firm with instant funding and challenge plans
- Accounts: simulated, funded with virtual capital
- Currencies: USD, EUR, GBP
- Account range: 5,000 to 5 million in the stated range; 600+ customisable accounts
- Profit share: up to 95%
- Regions targeted: English-speaking countries worldwide, mainly USA, UK, Australia and Tier 1 European countries

## Plan types

| Plan type | Profit target | Drawdown types listed | Profit share listed |
| --- | --- | --- | --- |
| Instant funding | None | Balance-trailing, equity-based | 95%, 70% |
| Challenge prop firm | 8% / 5% or 10% / 5% | Balance-based | 80% |

## Core rules

| Rule | Detail |
| --- | --- |
| Equity cap | Equity must not exceed or match the day's maximum balance minus margin; breach closes the account |
| Daily reset | Midnight CET |
| Max daily loss | 5%, 4% or 3% selected at checkout; breach closes the account |
| Max total drawdown | 10%, 8% or 6% selected at checkout; breach closes the account |

## Limits in dollars

| Account | Daily loss (5% / 4% / 3%) | Total drawdown (10% / 8% / 6%) |
| --- | --- | --- |
| 5K | $250 / $200 / $150 | $500 / $400 / $300 |
| 100K | $5,000 / $4,000 / $3,000 | $10,000 / $8,000 / $6,000 |

## Inconsistency Score

```text
score = best day profit / total PnL of reference period
example: 3,200 / 10,132 = 31.6%
after a further 2,000 day: 3,200 / 12,132 = 26.4%
```

A high score does not close the account. The score must stay below the plan maximum for a payout request.

## Prohibited practices

| Practice | Consequence |
| --- | --- |
| Martingale plus hedging | Strike system, three strikes close the account |
| News straddling (4-minute window) | Denial of payout; trading news and holding through the window are allowed |
| Gambling (over 3.5x most-used lot size) | Denial of payout; trading may continue the following month |
| Arbitrage, high-frequency trading, copy trading, cross-hedging, public third-party EAs, latency arbitrage, tick scalping, gap trading | Account closure |

## Markets

- Forex: majors, minors and exotics
- Metals: gold, silver, platinum, palladium
- Energy and commodities: Brent, WTI, natural gas, cocoa, coffee, corn, cotton, orange juice, soybean, sugar, wheat
- Indices: US30, US500, USTEC, DE40, UK100, JP225 and others
- Bonds: Euro Bund, Bobl, Schatz, UK Long Gilt, US T-Notes, US T-Bond, Japanese 10-year, BTP

## Payout flow

1. Buy a plan.
2. Get instant access.
3. Trade by the plan rules.
4. Reach the Inconsistency Score without breaking rules.
5. Request a payout to a bank account or wallet.

## Frequently asked questions

### Is OFP Funding a broker?

No. It does not accept deposits.

### Is instant funding live trading?

No. Accounts are simulated with virtual capital.

### Does a high Inconsistency Score close an account?

No, but it must stay below the plan's maximum for a payout request.

### Is news trading allowed?

Yes, except opening trades within the four-minute news window.

## Glossary

- Prop firm: proprietary trading firm that provides trading accounts and rules.
- Instant funding: access without an evaluation.
- Drawdown: the loss limit from a reference level.
- Inconsistency Score: best day profit divided by total PnL.
- Equity: balance plus floating profit or loss.

## Worked examples

### Daily loss in dollars

```text
daily_loss = account_size * daily_loss_pct
100,000 * 0.04 = 4,000
5,000   * 0.05 =   250
```

### Total drawdown in dollars

```text
max_drawdown = account_size * drawdown_pct
100,000 * 0.08 = 8,000
5,000   * 0.10 =   500
```

### Recovery gain required

```text
gain_needed = loss / (1 - loss)
10% loss -> 11.1% gain
6% loss  -> 6.4% gain
```

### Risk per trade

```text
losses_to_limit = daily_loss / risk_per_trade
4,000 / 500 = 8 losses
250 / 50    = 5 losses
```

These are general calculations for illustration and apply to any account.

## Time zone notes

- The daily reset is midnight CET.
- London in winter: 11pm the previous day.
- New York: late afternoon the previous day.
- Sydney: morning of the same day.

## Notes on the published tables

The plan comparison on the site has unlabelled columns, so plan-level details such as profit shares and drawdown types should be confirmed at checkout. Rule percentages and dollar examples above come from the rules section.

## Regional notes

[OFP Funding](https://ofpfunding.com/) targets English-speaking traders worldwide, mainly in the USA, UK, Australia and Tier 1 European countries. The rules are the same everywhere, but local regulations may affect whether prop firm services are available, so confirm this before signing up.

## Checklist before buying

- [ ] Confirm plan type and profit share
- [ ] Convert daily loss and drawdown into dollars
- [ ] Check the reset time in local hours
- [ ] Read prohibited practices
- [ ] Confirm payout conditions

## Disclaimer

Trading involves substantial risk of loss. Performance is hypothetical and accounts are simulated. This is not investment advice.
