# Paper trading and a staged go-live plan

Most automated strategies that look good in a backtest do not survive contact with the live market. The only way to find out cheaply is to move through a series of stages, each one closer to reality and each one with a clear test to pass before you move on.

This guide gives you a staged plan, from backtest to full stake, with the checks and the numbers to track at each step.

!!! danger "Real money"
    Stages 4 and 5 use real money. Nothing here is financial advice, and passing every stage does not mean a strategy will be profitable. The aim is to find problems while they are cheap.

!!! info "Prerequisites"
    - [Flumine Simulations](flumineSimulations.md) and [How to Automate - Part 5](How_to_Automate_5.md)
    - [Safeguards: kill switches, exposure limits and fat-finger protection](productionSafeguards.md). **Do not skip this.**
    - [Placing, replacing and cancelling orders](../api/apiPlacingOrders.md)

---

## The staged plan

```mermaid
flowchart LR
    S0[Stage 0<br/>Backtest on data] --> S1[Stage 1<br/>Simulate with the stream files]
    S1 --> S2[Stage 2<br/>Paper trade on live data]
    S2 --> S3[Stage 3<br/>Live, orders that<br/>will not match]
    S3 --> S4[Stage 4<br/>Live, minimum stakes]
    S4 --> S5[Stage 5<br/>Scale up slowly]
```

| Stage | Money at risk | Data | Main question |
|---|---|---|---|
| 0. Backtest | None | Historical | Is there any signal at all? |
| 1. Simulation | None | Historical stream files, replayed | Does the *bot* behave correctly, and does it survive realistic matching? |
| 2. Paper trading | None | Live | Does it work in real time, with real-time quirks? |
| 3. Wiring test | Almost none | Live | Do orders reach the Exchange, and can I control them? |
| 4. Minimum-stake live | Small | Live | Do real fills look like simulated fills? |
| 5. Scale | Growing | Live | Does it hold up as I increase size? |

!!! tip "Each stage has an exit test"
    Write down what you will measure and what result lets you advance **before** you start the stage. Deciding afterwards makes it too easy to talk yourself into going live.

---

## Stage 0: Backtest

A backtest on historical results tests an idea. It does not test a bot.

- Hold out data the model never saw.
- Beware of leakage and overfitting. See the [Golden Rules of Automation](goldenRulesOfAutomation.md).
- Use realistic prices (what you could actually have got, not the final price).
- Include commission.

If the idea fails here, stop. See [Backtesting ratings in Python](backtestingRatingsTutorial.md) for an example approach.

**Exit test:** a positive result on out-of-sample data after commission, with enough bets for the result to mean something.

---

## Stage 1: Simulate with stream files

Replay recorded market data through your **actual bot code** using Flumine's simulation mode. This checks the bot's logic and gives a first look at matching.

```python
# Outline only. See Flumine Simulations and How to Automate Part 5 for complete code.
from flumine import FlumineSimulation, clients

client = clients.SimulatedClient()
framework = FlumineSimulation(client=client)

strategy = MyStrategy(
    market_filter={"markets": ["/path/to/market_files/*.bz2"]},
)
framework.add_strategy(strategy)
framework.run()
```

Simulation is powerful but has known limits. The [Flumine Simulations](flumineSimulations.md) article lists them, including no cross-matching, no market impact, and no market catalogue data.

| Simulation assumes | Reality |
|---|---|
| Your order doesn't move the market | Large orders do |
| Your queue position is estimated | Real queue position depends on when others arrived |
| Data is perfectly delivered | Real streams lag, drop and reconnect |
| Fills happen as the model says | Fills can be partial or missed |

**What to track**

| Metric | Why |
|---|---|
| Number of bets, average stake | Sanity check |
| Matched % of orders placed | Fill rate, to compare with live later |
| Average price taken vs price seen when deciding | Slippage |
| P&L after commission | Result |
| Maximum drawdown | Pain tolerance |
| Results by segment (track, time to off, price band) | Where the edge is, and isn't |

**Exit test:** the bot runs through hundreds of markets without errors, every order obeys your safeguards, and results after commission are acceptable. Also make sure results don't depend on a single track, day or runner.

---

## Stage 2: Paper trading on live data

Paper trading runs your bot against **live** markets but sends **no real orders**. It exposes the problems backtests can't: real-time latency, streams that drop, scratchings, odd market states, and your own code failing at 3pm on a Saturday.

There are two common ways:

### Option A: Flumine paper-trading client

Flumine supports a paper-trading mode, which fills orders virtually against live data.

```python
# Outline only
from flumine import Flumine, clients

client = clients.BetfairClient(trading, paper_trade=True)
framework = Flumine(client=client)
framework.add_strategy(MyStrategy(market_filter=market_filter))
framework.run()
```

!!! note
    The paper-trading option, its name, and how it models fills may differ between Flumine versions. Check pip for your installed version, and read how it decides when a virtual order is matched.

### Option B: Your own dry-run flag

If you are not using Flumine, put one `if` at the single place your code sends orders.

```python
import os

MODE = os.environ.get("BOT_MODE", "PAPER")   # PAPER or LIVE. Default to the safe one.

def send_order(market_id, instruction, ref):
    if MODE != "LIVE":
        log_paper_order(market_id, instruction, ref)   # record what would have been placed
        return None
    return trading.betting.place_orders(market_id=market_id,
                                        instructions=[instruction],
                                        customer_strategy_ref=ref)
```

!!! warning "Default to safe"
    Make PAPER the default and require a deliberate setting to go LIVE. Print and log the mode at start-up and put it in every alert.

### Don't over-trust paper fills

A paper order is "matched" by a rule your code or library invents (for example "when the price trades through mine"). The real Exchange may not have filled you, because you may have been behind others in the queue, or your own bet might have changed the price.

Treat paper results as an **upper bound** on live performance, not a forecast.

### Using the delayed key

A delayed app key may be fine for checking that code runs, but delayed prices are generally not suitable for judging performance or timing. See the [API access map](../api/apiAccessMap.md).

### What to record in paper mode

Log, for each decision: time, market, runner, prices seen, why the bot acted, the order it *would* have sent, and when the virtual order matched (if at all). This becomes your comparison data in Stage 4.

**Exit test:** several days (ideally covering different race types, days and conditions) of running without crashes, unhandled states or alerts you can't explain. The behaviour and the number of bets should look like the simulation, and kill switch and reconnection tests pass.

---

## Stage 3: Wiring test with orders that will not match

Before you risk any real position, prove that live orders go where you think and that you can control them.

1. Use the live app key and the **minimum stake**.
2. Place a bet at a price **far from the market** so that it should not match.
3. Confirm it appears on the website and in `list_current_orders` with your `customer_strategy_ref`.
4. Cancel it from your bot, then confirm the balance is released.
5. Trigger your **kill switch** and confirm it stops orders and cancels what it should.
6. Disconnect the bot mid-run, reconnect, and check it rebuilds state from the Exchange without placing duplicates.

!!! warning "Unlikely is not impossible"
    A price that looks far away can still be hit if the market moves sharply, so keep the stake at the minimum. See the safe first test in [Placing, replacing and cancelling orders](../api/apiPlacingOrders.md#a-safe-first-test).

**Exit test:** every step works, and you've seen it work.

---

## Stage 4: Live at minimum stakes

Now run the bot for real, with the smallest stakes and tight limits.

| Setting | Suggested approach |
|---|---|
| Stake | Exchange minimum |
| Exposure limits | Set low, well under your daily loss tolerance |
| Markets | A narrow set you understand (for example one race type) |
| Duration | Long enough to collect a meaningful sample. (this depends on your strategy's bet frequency and variance) |
| Supervision | Watch it, with alerts on |

### Compare live against simulation and paper

This stage exists to measure the gap between your expectations and reality.

| Metric | Compare with | A big gap means |
|---|---|---|
| **Fill rate** (matched % of orders) | Simulation and paper | Queue position or market impact is worse than assumed |
| **Average price obtained vs price seen** | Simulation | Slippage or latency |
| **Order-to-match delay** | Paper | Latency problems |
| **P&L per bet** | Simulation | Edge smaller than hoped |
| **Rejections and errors** | Paper | Order handling bugs |
| **Which bets filled** | All bets signalled | **Fill bias**: you may only be filled when the market goes against you |

!!! important "Fill bias"
    If your orders tend to match when the price moves against you, and fail to match when it moves your way, live results will be worse than simulations. This is one of the most common reasons a strategy works on paper and not in practice. See the [Golden Rules of Automation](goldenRulesOfAutomation.md) on realistic backtests and fill bias.

```python
import pandas as pd

# One row per signalled bet, with columns you logged in each stage
df = pd.read_csv("bets_log.csv")   # stage, signalled, matched, price_seen, price_matched, stake, pnl

summary = (df.groupby("stage")
             .agg(bets=("signalled", "sum"),
                  matched=("matched", "sum"),
                  avg_slippage=("price_matched", "mean"),
                  total_pnl=("pnl", "sum")))
summary["fill_rate"] = summary["matched"] / summary["bets"]
print(summary)
```

**Exit test:** after enough bets for the numbers to be meaningful, live fill rate, slippage and P&L per bet sit within a gap you can explain and accept, with no safeguard failures.

!!! note "A small sample proves little"
    A few dozen bets at a short price can swing wildly on luck alone. Don't conclude a strategy "works" or "doesn't work" from a handful of results. The [Handling Variance](../mentalGame/handlingBadVariance.md) article covers judging decisions rather than short-term results.

---

## Stage 5: Scaling up

Increase size gradually, and only when the previous level has been stable.

| Rule | Why |
|---|---|
| Increase stakes in **small steps**, not jumps | Problems often appear at size |
| Change **one thing at a time** (stake, markets, or frequency) | So you know what caused any change |
| Re-run the comparison table after each step | Your own orders start moving prices |
| Keep daily loss and exposure limits **proportionate** | Don't loosen them just because you've been winning |
| Re-check liquidity | A strategy can run out of room before it runs out of edge |
| Expect the edge to shrink as you grow | Slippage and market impact rise with size |

!!! tip "Edge cliffs"
    The [Staking Methods](../gettingStarted/stakingMethods.md) article explains how an apparent edge can vanish with slightly worse prices. Always test how results change if you get one or two ticks worse than assumed.

---

## When to go backwards

Define stop conditions before going live, and honour them.

| Trigger | Action |
|---|---|
| Any safeguard failure or unexplained order | Stop. Go back to Stage 3. |
| Daily loss limit hit | Stop for the day. Review before restarting. |
| Fill rate or slippage far worse than the previous stage | Drop to the previous stage size or to paper |
| A code change to logic, data inputs or order handling | Re-run simulation and paper stages for that change |
| A change in market rules, data source or Exchange behaviour | Treat as a new strategy |
| You are making manual bets to "fix" a bad day | Stop. This is the mindset problem the [Mental Game](../mentalGame/intro.md) series covers. |

---

## Go or no-go checklist

Copy this and fill it in before each stage change.

| Question | Stage 2 to 3 | Stage 3 to 4 | Stage 4 to 5 |
|---|---|---|---|
| Written exit test defined in advance? | ☐ | ☐ | ☐ |
| Exit test passed with enough data? | ☐ | ☐ | ☐ |
| Kill switch tested at this stage? | ☐ | ☐ | ☐ |
| Safeguards from [Safeguards](productionSafeguards.md) in place? | ☐ | ☐ | ☐ |
| Reconnect and restart tested? | ☐ | ☐ | ☐ |
| Mode (PAPER or LIVE) clearly logged? | ☐ | ☐ | ☐ |
| Alerts reaching me without secrets? | ☐ | ☐ | ☐ |
| Maximum loss at the next stage acceptable to me? | ☐ | ☐ | ☐ |
| Comparison with the previous stage reviewed? | ☐ | ☐ | ☐ |

## Summary

- Move through **backtest, simulation, paper, wiring test, minimum stakes and then scale**, with a written exit test at each step.
- **Paper results are an upper bound.** Live fills are usually worse.
- Measure **fill rate, slippage and fill bias** and compare across stages.
- **Scale slowly**, one change at a time, with limits that stay proportionate.
- **Define stop conditions in advance** and go backwards when they trigger.

## Where to go next

1. [Safeguards: kill switches, exposure limits and fat-finger protection](productionSafeguards.md)
2. [Flumine Simulations](flumineSimulations.md)
3. [Golden Rules of Automation](goldenRulesOfAutomation.md)
4. [Handling Variance](../mentalGame/handlingBadVariance.md)

