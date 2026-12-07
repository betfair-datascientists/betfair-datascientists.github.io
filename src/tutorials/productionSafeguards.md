# Safeguards: kill switches, exposure limits and fat-finger protection

A betting bot can lose money faster than you can react. A typo, a bad data feed, a runaway loop or a strategy that stops working can all place hundreds of orders before you notice. Safeguards are the code that stops that happening.

This article describes a layered set of protections you should build **before** your first live bet. It builds on the [Golden Rules of Automation](goldenRulesOfAutomation.md), in particular rules on staking, bankroll limits and error handling.

!!! danger "Real money"
    Everything here is about limiting damage from mistakes. None of it guarantees profit or removes risk. This is educational material, not financial advice. See the end of the article for review requirements.

!!! info "Prerequisites"
    - [Placing, replacing and cancelling orders](../api/apiPlacingOrders.md)
    - [Streaming API fundamentals](../api/apiStreamingFundamentals.md) (helpful for the stale-data section)

---

## The idea: defence in depth

No single check is enough. Layer them so that when one fails, another catches the problem.

```mermaid
flowchart TD
    S[Strategy decides to bet] --> L1[1. Order checks<br/>price, size, liability]
    L1 --> L2[2. Position limits<br/>per market and per strategy]
    L2 --> L3[3. Data and market checks<br/>fresh data, market open, runner active]
    L3 --> L4[4. Circuit breakers<br/>loss, error rate and order rate]
    L4 --> L5[5. Kill switch<br/>one switch stops everything]
    L5 --> P[Place order]
    P --> M[6. Monitoring and alerts]
```

| Layer | Question it answers |
|---|---|
| Order checks | Is this single order sane? |
| Position limits | Is my total exposure acceptable? |
| Data and market checks | Is the world the way my strategy thinks it is? |
| Circuit breakers | Is the bot behaving abnormally? |
| Kill switch | Can I stop everything right now? |
| Monitoring | Will I know when something is wrong? |

---

## 1. Fat-finger and order sanity checks

"Fat finger" errors are mistakes like an extra zero in a stake or a price entered the wrong way round. Catch them in code, on every order, without exception.

| Check | Example rule | Protects against |
|---|---|---|
| **Maximum stake** | Back stake at most $10 | A bug that multiplies stake |
| **Maximum liability** | Lay liability at most $50 | Lay at long odds (liability is `size × (price − 1)`) |
| **Minimum stake** | Not below the Exchange minimum | Rejected orders and noisy logs |
| **Valid price** | On the ladder, 1.01 to 1000 | `INVALID_ODDS` errors |
| **Price sanity vs market** | Within X ticks of last traded price | Fat-finger prices, stale prices |
| **Side sanity** | Back at or above the best back, lay at or below the best lay (for your strategy) | Crossed-up logic bugs |
| **Positive numbers** | Size and price greater than zero, not NaN | Bad model output |

```python
import math

MAX_STAKE = 10.00
MAX_LIABILITY = 50.00
MAX_PRICE_DEVIATION = 0.20   # 20% away from last traded price

def liability(side: str, size: float, price: float) -> float:
    return size if side == "BACK" else size * (price - 1)

def check_order(side, size, price, last_traded_price):
    if any(math.isnan(x) or x <= 0 for x in (size, price)):
        raise ValueError("size and price must be positive numbers")
    if not 1.01 <= price <= 1000:
        raise ValueError("price outside the valid range")
    if size > MAX_STAKE:
        raise ValueError(f"stake {size} above limit {MAX_STAKE}")
    if liability(side, size, price) > MAX_LIABILITY:
        raise ValueError("liability above limit")
    if last_traded_price:
        deviation = abs(price - last_traded_price) / last_traded_price
        if deviation > MAX_PRICE_DEVIATION:
            raise ValueError(f"price is {deviation:.0%} away from last traded price")
```

!!! tip "Fail closed"
    If a check cannot run (for example, no last traded price), the safe default is **do not bet**, not "assume it's fine".

!!! note "Set limits from your risk appetite, not from your strategy"
    The numbers above are examples only. Choose limits you would be comfortable losing in full on a bad day, and keep them well inside your bankroll.

---

## 2. Exposure and position limits

Order checks look at one bet. Exposure limits look at the total.

| Limit | Scope | Example |
|---|---|---|
| **Per selection** | One runner | Max $25 net exposure |
| **Per market** | One race | Max $100 net exposure |
| **Per strategy** | All markets for one strategy | Max $300 open exposure |
| **Per account** | Everything | Max $1,000 open exposure |
| **Open orders** | Count | Max 20 unmatched orders |
| **Orders per minute** | Rate | Max 30 order operations a minute |

### One bet per market guard

A simple but very effective rule: remember what you have already bet on, and refuse to bet again.

```python
class BetGuard:
    def __init__(self):
        self.bet_markets = set()

    def can_bet(self, market_id: str) -> bool:
        return market_id not in self.bet_markets

    def record(self, market_id: str):
        self.bet_markets.add(market_id)
```

!!! warning "Memory is not enough"
    If your bot restarts, an in-memory guard forgets everything and may bet again. On start-up, **load your open and recent orders** with `list_current_orders` (using a `customer_strategy_ref`) and rebuild your state before placing anything. Persist state to disk or a database where it matters.

### Using exposure from Flumine

Flumine strategies accept exposure limits and run order validation for you. For example:

```python
strategy = MyStrategy(
    market_filter=market_filter,
    max_order_exposure=10,        # per order
    max_selection_exposure=25,    # per runner
    max_trade_count=1,            # trades per runner
)
```

Library controls are a good first line, but don't make them your **only** line. Keep your own checks as well, so that a library change or a misconfiguration cannot silently remove protection.

---

## 3. Data and market checks

Many expensive mistakes come from acting on data that is no longer true.

| Check | Why |
|---|---|
| **Market status is `OPEN`** | Don't bet on suspended or closed markets |
| **Runner status is `ACTIVE`** | Scratched runners change the whole market (reduction factors) |
| **In-play flag is what you expect** | A strategy built for pre-race should not run in-play (**Fuzzy:** check current rules on in-play automation) |
| **Data is fresh** | A stream that stopped updating shows old prices that look current |
| **Prices are plausible** | Back price at or below the lay price, nothing negative or zero |
| **Time to the off is in your window** | Don't bet outside the period you tested |
| **Model output is valid** | No missing, NaN or out-of-range predictions |
| **Enough liquidity** | Don't bet where the market is too thin to trust |

### Stale data guard

```python
import time

MAX_DATA_AGE_SECONDS = 5

class FreshnessGuard:
    def __init__(self):
        self.last_update = 0.0

    def touch(self):
        self.last_update = time.time()

    def is_fresh(self) -> bool:
        return (time.time() - self.last_update) <= MAX_DATA_AGE_SECONDS
```

Call `touch()` whenever you receive a message (including heartbeats), and refuse to bet when `is_fresh()` is false. A dead stream is one of the most common causes of bad orders. See [Streaming API fundamentals](../api/apiStreamingFundamentals.md#reconnection-and-resubscription).

### Handle scratchings explicitly

When a runner is removed, prices elsewhere shift. Decide ahead of time what your bot does: usually, **cancel unmatched orders in that market and stand aside**. See [Understanding the data model](../api/apiDataModel.md#runner-status).

---

## 4. Circuit breakers

A circuit breaker stops the bot automatically when behaviour looks wrong, without waiting for you.

| Breaker | Trips when | Typical response |
|---|---|---|
| **Daily loss limit** | Net loss for the day exceeds X | Stop betting, cancel unmatched orders, alert |
| **Drawdown limit** | Losses exceed X from peak | Stop and review |
| **Error-rate limit** | More than N API errors in M minutes | Pause, alert |
| **Order-rate limit** | More than N orders in M minutes | Pause, alert |
| **Rejection streak** | N consecutive rejected orders | Stop, because something is systematically wrong |
| **Unmatched ratio** | Orders mostly unmatched or stuck | Review strategy and pricing |
| **Reconciliation mismatch** | Your records differ from the Exchange | Stop until resolved |

```python
import time
from collections import deque

class CircuitBreaker:
    def __init__(self, max_events: int, window_seconds: int):
        self.max_events = max_events
        self.window = window_seconds
        self.events = deque()
        self.tripped = False

    def record(self):
        now = time.time()
        self.events.append(now)
        while self.events and now - self.events[0] > self.window:
            self.events.popleft()
        if len(self.events) > self.max_events:
            self.tripped = True

order_rate = CircuitBreaker(max_events=30, window_seconds=60)
error_rate = CircuitBreaker(max_events=5, window_seconds=300)
```

!!! important "A tripped breaker stays tripped"
    Don't let a breaker reset itself automatically. A human should look at why it tripped, then deliberately restart.

!!! note "Profit and loss from the Exchange, not from your head"
    Calculate the loss limit from data you retrieve (for example `list_cleared_orders` or market P&L), not only from your own bookkeeping, so that bugs in your calculations cannot hide losses.

---

## 5. The kill switch

You need a way to stop the bot **immediately**, from anywhere, without logging into the server and debugging.

| Method | How | Notes |
|---|---|---|
| **Flag file** | The bot checks for a file such as `STOP` before every order | Simplest. Create the file to stop. |
| **Environment or config flag** | Bot re-reads a setting | Needs a restart or a re-read |
| **Remote switch** | A value in a cloud store or database | Lets you stop it from your phone |
| **Process kill** | Stop the service | Last resort, because open orders stay in the market |

```python
import os

KILL_FILE = "STOP"

def kill_switch_active() -> bool:
    return os.path.exists(KILL_FILE)

def place_if_allowed(...):
    if kill_switch_active():
        return  # do nothing
    ...
```

### What the kill switch should do

Decide this in advance, write it down, and test it:

1. **Stop placing new orders** (always).
2. **Cancel unmatched orders**, in most cases. Remember `PERSIST` orders stay in-play unless cancelled.
3. **Leave matched bets alone**, because they cannot be undone. Closing out positions is a separate decision.
4. **Send an alert** saying the switch fired and why.
5. **Log the final state** of all open orders.

!!! warning "Test your kill switch"
    A kill switch you have never used is a hope, not a control. Trigger it deliberately while running with minimum stakes (or in simulation), and confirm it stops orders and cancels what you expect.

!!! tip "Cancel everything from outside the bot"
    Keep a tiny separate script that logs in and calls `cancel_orders` with no market ID (cancelling all your unmatched orders). If your main bot hangs or crashes, you can run this by hand. 

---

## 6. Monitoring and alerting

Safeguards stop damage. Monitoring tells you something happened.

| Signal | Alert on |
|---|---|
| **Heartbeat** | The bot sends "I'm alive" every few minutes. Alert when it stops (a dead man's switch). |
| **Errors** | Any exception, login failure, or error spike |
| **Breaker trips** | Immediately |
| **Large orders or exposure** | Anything near your limits |
| **Daily summary** | Orders placed, matched, P&L, errors |
| **Unexpected state** | Orders you did not expect, or a mismatch with the Exchange |

The site already uses Discord webhooks in [Flumine Results to CSV Files](resultsLoggingTutorial.md). The same pattern works for alerts:

```python
import os
import requests

def alert(message: str):
    url = os.environ.get("ALERT_WEBHOOK_URL")
    if not url:
        return
    try:
        requests.post(url, json={"content": message[:1800]}, timeout=5)
    except requests.RequestException:
        pass  # never let alerting break the bot
```

!!! danger "Don't put secrets or personal data in alerts"
    Alerts are often sent to chat tools. Never include credentials, session tokens, certificate contents or any customer personal data. Keep to market IDs, bet IDs and counts.

!!! tip "Keep logs useful"
    Log every decision with its inputs: the market, the runner, the prices seen, the check results, the order sent, and the response. Without this you cannot reconstruct a bad day. See [Flumine Results to CSV Files](resultsLoggingTutorial.md) for a logging approach.

---

## 7. Start-up and shutdown discipline

| At start-up | At shutdown |
|---|---|
| Confirm you are on the intended key (delayed or live) and the intended account | Stop placing new orders |
| Load open orders and reconcile before betting | Cancel unmatched orders (unless you deliberately keep them) |
| Check balance and exposure | Log final state |
| Check the clock and time zone | Close the stream and log out cleanly |
| Check the kill switch is **not** set, and is working | Send a summary |

!!! tip "Make the environment obvious"
    Print and log which mode you are in ("SIMULATION", "PAPER" or "LIVE") when the bot starts and in every alert. Many costly mistakes are "I thought I was in test mode".

---

## 8. When something goes wrong: a runbook

Write this down before you need it.

1. **Stop**. Trigger the kill switch.
2. **Cancel** unmatched orders (use your out-of-band script if needed).
3. **Look** at the Exchange, not your logs. Check your current orders and matched bets on the website or via `list_current_orders`.
4. **Record** what you see, with times.
5. **Don't rush to fix by betting**. Chasing a loss with manual bets is the classic way to make an incident worse. The [Mental Game](../mentalGame/intro.md) series covers this.
6. **Find the cause** from the logs.
7. **Fix and test** in simulation or paper mode.
8. **Restart deliberately** with reduced limits, then raise them again over time.
9. **Write a short post-mortem**: what happened, why the safeguards didn't catch it earlier, and what you changed.

---

## A starter checklist

Before your first live bet, you should be able to say yes to each of these.

- [ ] Maximum stake and liability enforced in code on **every** order
- [ ] Price validated against the ladder and against the market
- [ ] One-bet-per-market (or equivalent) guard, rebuilt from the Exchange on restart
- [ ] Per-market, per-strategy and account exposure limits
- [ ] Market status, runner status and data freshness checked before every order
- [ ] Daily loss limit and error and order-rate breakers that **stay tripped**
- [ ] A kill switch that I have **tested**
- [ ] An out-of-band "cancel everything" script
- [ ] Heartbeat and alerts that reach me, without secrets
- [ ] Logs detailed enough to reconstruct any bet
- [ ] A written runbook and a clear label for the mode I'm running in

## Where to go next

1. [Paper trading and a staged go-live plan](paperTradingGoLive.md): prove the bot with no money, then with small money.
2. [Golden Rules of Automation](goldenRulesOfAutomation.md)
3. [Flumine Simulations](flumineSimulations.md)
