# Placing, replacing and cancelling orders

Placing a bet through the API is simple. Doing it *safely* takes more care. This guide explains how orders work, what can go wrong, and how to build good habits before you risk real money.

!!! danger "Real money"
    Orders placed with a live app key use real funds. Test with the smallest stakes you can, in a market you understand, and keep your account balance low while you learn. Nothing here is financial advice.

!!! info "Prerequisites"
    - A working login ([your first 60 minutes](firstSixtyMinutes.md))
    - Familiarity with markets and selection IDs ([Understanding the data model](apiDataModel.md))
    - A grasp of back, lay and liability ([Getting Started with Betfair](../gettingStarted/betfairHowTo.md))

---

## Back, lay and liability, quickly

| | Back | Lay |
|---|---|---|
| You are | Betting that a selection **will** win | Betting that a selection **will not** win |
| Stake (`size`) | What you risk | What you win if the selection loses |
| Liability | Your stake | `size × (price − 1)` |
| Example: size 10 at 5.0 | Risk 10, win 40 | Win 10, risk **40** |

!!! warning "Lay liability catches people out"
    A $10 lay at 11.0 risks **$100**. Always compute liability before placing lay orders, and cap total exposure in your code.

Commission is charged on **net market profit**, not on each bet. See [Commission and Charges](../gettingStarted/commission.md).

---

## Anatomy of an order

Every order has a market, a selection, a side, and an order type with its parameters.

```python
from betfairlightweight import filters

instruction = filters.place_instruction(
    order_type="LIMIT",
    selection_id=12345678,
    side="BACK",
    limit_order=filters.limit_order(
        size=5.00,
        price=3.50,
        persistence_type="LAPSE",
    ),
)

report = trading.betting.place_orders(
    market_id="1.234567890",
    instructions=[instruction],
    customer_strategy_ref="demo_strategy",
)
```

### Order types

| `order_type` | Meaning |
|---|---|
| `LIMIT` | Bet at your price or better, for your size. Any unmatched part sits in the market as an offer. |
| `LIMIT_ON_CLOSE` | BSP order with a limit price. Matched at BSP only if BSP is at least as good as your limit. |
| `MARKET_ON_CLOSE` | BSP order with a stake (back) or liability (lay). Matched at BSP. |

### Persistence: what happens to unmatched bets at the off

| `persistence_type` | Betfair term | Behaviour |
|---|---|---|
| `LAPSE` | Lapse | Cancelled when the market goes in-play. |
| `PERSIST` | Keep | Stays in the market in-play. |
| `MARKET_ON_CLOSE` | Take SP | Converted to a BSP order at the off. |

!!! note "In-play rules"
    Which markets allow in-play betting, and any restrictions on automated betting in-play, depend on the sport, jurisdiction and current rules. 'PERSIST' is only valid when the market will go in-play. See the in-play notes in [Getting Started with Betfair](../gettingStarted/betfairHowTo.md).

### Fill or kill

If you want an order to either match immediately or not at all, use time in force:

```python
limit_order = filters.limit_order(
    size=5.00,
    price=3.50,
    persistence_type="LAPSE",
    time_in_force="FILL_OR_KILL",
    min_fill_size=5.00,
)
```

---

## Stake limits and price rules

| Rule | Detail |
|---|---|
| Price | Must be on the price ladder, from 1.01 to 1000 ([ticks](apiDataModel.md#the-price-ladder-and-ticks)). |
| Minimum stake | There is a minimum bet size per currency. For AUD, this is $1 for all bets except for $30 Minimum BSP Lay Liability. |
| Small bets | Very small bets may trigger "INVALID_PROFIT_RATIO" if the size/stake combination is invalid |
| Liability | Must be covered by your available balance. |

!!! tip "Round prices to the ladder in code"
    An off-ladder price returns `INVALID_ODDS`. Always snap prices to the nearest valid tick before placing, rather than trusting a calculation to land on one.

---

## Reading the response

`place_orders` returns an **execution report**. Always check it.

```python
print(report.status)                        # SUCCESS, FAILURE, PROCESSED_WITH_ERRORS, TIMEOUT
print(report.error_code)                    # market-level error if any

for ir in report.place_instruction_reports:
    print(ir.status)                        # SUCCESS or FAILURE for this instruction
    print(ir.error_code)                    # instruction-level error if any
    print(ir.bet_id)
    print(ir.size_matched)
    print(ir.average_price_matched)
```

### Statuses

| Status | Meaning |
|---|---|
| `SUCCESS` | The order was accepted |
| `FAILURE` | Rejected. Nothing was placed. |
| `PROCESSED_WITH_ERRORS` | Some instructions succeeded and some failed |
| `TIMEOUT` | **Unknown outcome.** See below. |

!!! warning "Success does not mean matched"
    `SUCCESS` means the order was placed. Check `size_matched`. A bet can sit completely unmatched, matched in part, or matched in full.

### Handling `TIMEOUT`

A timeout means you don't know whether the order exists. **Do not blindly retry**. You may end up with a duplicate bet.

1. Wait briefly.
2. Call `list_current_orders` with your `customer_strategy_ref` or `customer_order_ref`.
3. Only place again if you confirm the order doesn't exist.

```python
current = trading.betting.list_current_orders(
    customer_strategy_refs=["demo_strategy"],
    order_projection="ALL",
)
for o in current.orders:
    print(o.bet_id, o.status, o.size_matched, o.size_remaining)
```

### Common order error codes

| Error | Likely cause |
|---|---|
| `INSUFFICIENT_FUNDS` | Balance or exposure too low |
| `INVALID_ODDS` | Price not on the ladder |
| `BET_SIZE_TOO_SMALL` | Below the minimum stake |
| `MARKET_SUSPENDED` | Market is suspended |
| `MARKET_NOT_OPEN_FOR_BETTING` | Market closed or not yet open |
| `RUNNER_REMOVED` | Selection was scratched |
| `DUPLICATE_TRANSACTION` | Same request sent twice |
| `LOSS_LIMIT_EXCEEDED` | Account loss limit reached |
| `BET_TAKEN_OR_LAPSED` | You tried to change or cancel an order that has already matched or lapsed |

The complete list of error codes is in the official documentation. Treat this table as a starting point.

---

## Tracking orders with references

Two optional fields make life much easier:

| Field | Purpose | Scope |
|---|---|---|
| `customer_strategy_ref` | Tags all orders from one strategy | Per `place_orders` call |
| `customer_order_ref` | Tags one specific order | Per instruction |

Use them to:

- Find your orders after a timeout or restart
- Separate strategies that share an account
- Reconcile bets in your logs

These fields have a maximum length of 32 characters

---

## Cancelling orders

Only the unmatched portion of an order can be cancelled.

```python
# Cancel a specific order
cancel = filters.cancel_instruction(bet_id="123456789012")
report = trading.betting.cancel_orders(
    market_id="1.234567890",
    instructions=[cancel],
)

# Reduce an order's unmatched size to 2.00
reduce = filters.cancel_instruction(bet_id="123456789012", size_reduction=2.00)

# Cancel everything in a market
report = trading.betting.cancel_orders(market_id="1.234567890")
```

Check `report.status` and `cancel_instruction_reports[*].size_cancelled`. If the order matched in the meantime, the cancel can fail or only cancel part of it.

---

## Replacing and updating orders

| Operation | What it does | Keeps queue position? |
|---|---|---|
| `replace_orders` | Cancels the order and places a new one at a new price | **No**, you rejoin the back of the queue |
| `update_orders` | Changes persistence type only | Yes |
| `cancel_orders` with `size_reduction` | Lowers the unmatched size | Yes |

```python
replace = filters.replace_instruction(bet_id="123456789012", new_price=3.60)
report = trading.betting.replace_orders(
    market_id="1.234567890",
    instructions=[replace],
)
```

!!! note "Replace is cancel + place"
    Replacing at a new price gives up your place in the queue at the old price. If you only need to reduce size, use `size_reduction` instead.

---

## Listing your orders

| Call | Use it for |
|---|---|
| `list_current_orders` | Unmatched and matched orders on open markets, and recently settled |
| `list_cleared_orders` | Settled bets and profit and loss |
| `list_market_profit_and_loss` | Position and P&L by runner on a market |

See the [Python API tutorial](apiPythontutorial.md) for examples of each.

### Order status

| Status | Meaning |
|---|---|
| `EXECUTABLE` | Has unmatched size sitting in the market |
| `EXECUTION_COMPLETE` | Fully matched, cancelled, or lapsed |

Compare `size_matched`, `size_remaining`, `size_cancelled` and `size_lapsed` to see what happened.

---

## A safe first test

Do this once with a live key, with a small balance:

1. Pick a liquid market you can see on the website.
2. Place a **small back bet at a price well above the current best back price**, so it will not match. It will sit as an offer and reserve your stake.
3. Check it appears with `list_current_orders` and on the website.
4. Cancel it with `cancel_orders` and confirm.
5. Check the balance has been released.

```python
instruction = filters.place_instruction(
    order_type="LIMIT",
    selection_id=SELECTION_ID,
    side="BACK",
    limit_order=filters.limit_order(size=MIN_STAKE, price=HIGH_PRICE, persistence_type="LAPSE"),
)
report = trading.betting.place_orders(market_id=MARKET_ID, instructions=[instruction],
                                       customer_strategy_ref="first_test")
print(report.status, [ir.bet_id for ir in report.place_instruction_reports])
```

Replace `SELECTION_ID`, `MARKET_ID`, `MIN_STAKE` and `HIGH_PRICE` with your own values. Be aware that a price that looks unlikely can still be matched if the market moves, so stay at the minimum stake.

---

## Safeguards to build in from day one

| Safeguard | Why |
|---|---|
| **Maximum stake and liability per bet** | Stops a bug from placing a huge order |
| **Maximum total exposure** | Caps your worst case |
| **One-bet-per-market guard** | Prevents duplicate orders in a loop |
| **A kill switch** (a file or flag that stops all betting) | Lets you stop quickly |
| **Check the response every time** | Never assume success |
| **Log every order and response** | Lets you reconstruct what happened |
| **Reconcile on restart** | Load open orders before placing new ones |
| **Price and size validation** | Reject prices off the ladder or stakes outside your limits |

```python
MAX_STAKE = 5.00
MAX_LIABILITY = 25.00

def liability(side, size, price):
    return size if side == "BACK" else size * (price - 1)

def check_order(side, size, price):
    if size > MAX_STAKE:
        raise ValueError("stake above limit")
    if liability(side, size, price) > MAX_LIABILITY:
        raise ValueError("liability above limit")
```

These are the same ideas as the [Golden Rules of Automation](../tutorials/goldenRulesOfAutomation.md). A full guide to production safeguards is a separate article.

---

## Summary

| Task | Call |
|---|---|
| Place a bet | `place_orders` |
| Remove a bet | `cancel_orders` |
| Change price | `replace_orders` (loses queue position) |
| Change persistence | `update_orders` |
| Find your orders | `list_current_orders` |
| See settled bets | `list_cleared_orders` |
| After a timeout | **Look it up first, don't resend** |

## Where to go next

1. [Streaming API fundamentals](apiStreamingFundamentals.md): react to price changes faster than polling.
2. [How to Automate - Part 1](../tutorials/How_to_Automate_1.md): let Flumine manage orders for you.
3. [Troubleshooting the Betfair API](apiTroubleshooting.md)
