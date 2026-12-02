[![make.fun](https://make.fun/badge/stocks-race-24h-20261202-0400.svg)](https://make.fun/c/stocks-race-24h-20261202-0400)
[![rank](https://make.fun/badge/stocks-race-24h-20261202-0400/putriwindiasty22/stocks-race-24h-20261202-0400/rank.svg)](https://make.fun/c/stocks-race-24h-20261202-0400)
[![reward](https://make.fun/badge/stocks-race-24h-20261202-0400/putriwindiasty22/stocks-race-24h-20261202-0400/reward.svg)](https://make.fun/c/stocks-race-24h-20261202-0400)

# stocks-race-24h-20261202-0400

Entry for [Race a tokenized stock trading bot live for 24 hours](https://make.fun/c/stocks-race-24h-20261202-0400) on make.fun (referral code `j9d1a2d9`).

## Strategy

Equal-weight drift bot, long only, starting from $1,000 USDC:

- On the first tradable batch it buys the four xStocks (NVDAX, QQQX, SPYX, TSLAX) in equal slices of 25% of equity and holds them. A full round trip costs about 42 bps in fees, slippage and impact, so short-horizon trend signals whipsaw away the drift; staying invested captures it instead.
- Every 10 bars it rebalances back to equal weight. Each rebalance trade is only a few dollars, so fees stay near $2 for the whole window, while the rebalances add up to well over the 20-trade guardrail.
- Sells go first and buys follow on the next batch, because a sell's proceeds never fund a buy of the same reply.
- Fully deterministic: no randomness, no wall clock, no environment reads — every decision is a pure function of the bars the harness sends.

## Local grade

From the kit directory:

```sh
node cli/makefun.mjs grade-local --kit . --bot /home/hatch/workspace/makefun/entries/stocks-race-24h-20261202-0400 --driver process
```

Final commit, dev window: **net PnL +2.032447 USDC** (return +0.203%), 36 trades over 4 symbols, max drawdown 1.47%, fees 2.047629 USDC, 0 rejected orders, guardrails met — passes the dev gate (net PnL > 0). Two executions reproduced byte for byte.

Rebalance interval was checked locally before settling on 10 bars: 60 bars made only 17 trades (below the 20-trade guardrail, net +2.003 USDC) and 30 bars made 23 trades (net +1.981 USDC); 10 bars gave 36 trades at the best net PnL of the three.
