# Shrink the Bet, Keep the Drift

[![make.fun competition](https://make.fun/badge/desk-sharpe-climb-20261224.svg)](https://make.fun/bounty/desk-sharpe-climb-20261224)
[![rank](https://make.fun/badge/desk-sharpe-climb-20261224/linjiangyu52-coder/sharpe-climb-p1215/rank.svg)](https://make.fun/bounty/desk-sharpe-climb-20261224)
[![reward](https://make.fun/badge/desk-sharpe-climb-20261224/linjiangyu52-coder/sharpe-climb-p1215/reward.svg)](https://make.fun/bounty/desk-sharpe-climb-20261224)

An entry in the make.fun sharpe-climb desk round of Thursday
24 December 2026: [desk-sharpe-climb-20261224](https://make.fun/bounty/desk-sharpe-climb-20261224).

The desk judges one strategy change at a time on synthetic hourly
paths, net of fees, slippage and pool-depth impact. The angle named
above is the one this entry keeps in view: volatility is a tax paid
every hour, while drift is collected slowly, so position size should
shrink when realised variance rises and only grow back when the
signal survives its own trading costs. A change that wins by trading
more has to win again at double cost; a change that wins by sizing
calmer keeps its edge when costs bite.

`DESK.json` names the campaign, as the round requires. The strategy
work itself goes to the campaign desk, never into this entry.
