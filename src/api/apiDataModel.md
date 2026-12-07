# Understanding the Betfair data model

Before you can find a market, read a price or place a bet, you need to know how the Exchange organises its data. Most early API confusion comes from mixing up the same few concepts: event types, events, markets, runners and selection IDs.

This page gives you a mental map. Once you have it, every other API call makes sense.

!!! info "Prerequisites"
    You should have an app key and a working login. If not, start with [your first 60 minutes with the Betfair API](firstSixtyMinutes.md).

---

## The hierarchy

```mermaid
flowchart TD
    ET[Event type<br/>e.g. Horse Racing] --> C[Competition<br/>e.g. AFL, EPL]
    ET --> E[Event<br/>e.g. a match or a race meeting]
    C --> E
    E --> M[Market<br/>e.g. Match Odds or Race 4 Win]
    M --> R[Runner<br/>e.g. a horse or a team]
```

| Level | What it is | Example | Identified by |
|---|---|---|---|
| **Event type** | A sport or category | Horse Racing, Soccer, Tennis | `eventType.id` |
| **Competition** | A tournament or league (not used for racing) | English Premier League | `competition.id` |
| **Event** | One fixture, or one racing meeting | Collingwood v Carlton, or Flemington | `event.id` |
| **Market** | A single thing you can bet on | Match Odds, or Race 4 Win | `marketId` |
| **Runner** | One selection inside a market | A horse, a team, "Over 2.5" | `selectionId` |

!!! tip "Racing is shaped differently"
    For horse and greyhound racing, the **event is the meeting** (for example, a venue on a day) and each **race is a separate market** inside it. There is no competition level. A soccer match, by contrast, is one event containing many markets (Match Odds, Over/Under, Correct Score and so on).

---

## Event types

Event types are the top level. A few you will use often:

| Event type | ID |
|---|---|
| Soccer | `1` |
| Tennis | `2` |
| Cricket | `4` |
| Horse Racing | `7` |
| Greyhound Racing | `4339` |

!!! note "Always look IDs up"
    Other sports have their own IDs (for example, AFL and rugby league). Don't hard-code an ID from memory. Call `list_event_types()` and read the result, as shown in [your first 60 minutes](firstSixtyMinutes.md).

---

## IDs you will see everywhere

| ID | Looks like | Notes |
|---|---|---|
| `marketId` | `1.234567890` | A string. Keep it as text, never convert it to a number (you will lose the format). |
| `eventId` | `32456789` | Identifies the event or meeting. |
| `selectionId` | `12345678` | Identifies a runner. |
| `handicap` | `0` | Used for handicap markets. Usually `0`. |
| `betId` | `123456789012` | Identifies one of your orders. |

!!! warning "Selection IDs are not unique across the Exchange"
    A `selectionId` identifies a runner *within a market*, but the same ID can be reused in other markets for the same participant. Always identify a runner by the pair **(marketId, selectionId)**. In handicap markets, the triple **(marketId, selectionId, handicap)** is required.

---

## Market types

Each market has a **market type code**. You use it to filter.

| Code | Meaning | Typical use |
|---|---|---|
| `WIN` | Win market | Racing (horses and greyhounds) |
| `PLACE` | Place market | Racing |
| `OTHER_PLACE` | Alternative place market | Racing |
| `MATCH_ODDS` | Match result | Soccer, rugby |
| `MONEY_BACK_2ND` | Cashback 2nd market | Racing (see [Cashback 2nd Markets](../gettingStarted/2ndPlaceVoid.md)) |
| `OVER_UNDER_25` (and similar) | Goals line markets | Soccer |
| `CORRECT_SCORE` | Exact result | Soccer |

**Fuzzy:** the full list of market type codes is long and changes over time. Use `list_market_types()` to see what is currently available for your filter.

```python
import betfairlightweight
from betfairlightweight import filters

types = trading.betting.list_market_types(
    filter=filters.market_filter(event_type_ids=["7"], market_countries=["AU"])
)
for t in types:
    print(t.market_type, t.market_count)
```

---

## Two views of the same market: catalogue vs book

This is the single most important idea in the API.

| | `listMarketCatalogue` | `listMarketBook` |
|---|---|---|
| Answers | "What is this market?" | "What is happening in it right now?" |
| Contains | Names, venue, start time, runner names, market description | Prices, volumes, status, your orders |
| Changes | Rarely | Constantly |
| How often to call | Once, then cache | Repeatedly (or use [streaming](apiStreamingFundamentals.md)) |
| Max results per call | Limited by `max_results` | Limited by data weight (see [Troubleshooting](apiTroubleshooting.md)) |

**You need both.** The book has prices but no names. The catalogue has names but no prices. Join them on `selection_id`:

```python
catalogue = trading.betting.list_market_catalogue(
    filter=filters.market_filter(event_type_ids=["7"], market_countries=["AU"], market_type_codes=["WIN"]),
    market_projection=["EVENT", "RUNNER_DESCRIPTION", "MARKET_START_TIME", "MARKET_DESCRIPTION"],
    max_results=1,
    sort="FIRST_TO_START",
)[0]

names = {r.selection_id: r.runner_name for r in catalogue.runners}

book = trading.betting.list_market_book(
    market_ids=[catalogue.market_id],
    price_projection=filters.price_projection(price_data=["EX_BEST_OFFERS"]),
)[0]

for runner in book.runners:
    print(names[runner.selection_id], runner.status)
```

### Market projections (what the catalogue returns)

By default the catalogue returns very little. Ask for what you need:

| Projection | Adds |
|---|---|
| `EVENT` | Event name, venue, country, timezone |
| `RUNNER_DESCRIPTION` | Runner names |
| `RUNNER_METADATA` | Extra runner data (racing: jockey, barrier and so on) |
| `MARKET_START_TIME` | Scheduled start time |
| `MARKET_DESCRIPTION` | Rules, market type, turn-in-play settings and more |
| `COMPETITION` | Competition details |

Ask only for what you use. Smaller requests are faster and less likely to hit data limits.

---

## Reading a market book

### Market status

| Status | Meaning |
|---|---|
| `OPEN` | Accepting bets |
| `SUSPENDED` | Temporarily not accepting bets (for example, at the off in racing, or after a goal) |
| `CLOSED` | Settled |
| `INACTIVE` | Not available |

Also check `inplay` (bool) to see if the market is turned in-play.

### Runner status

| Status | Meaning |
|---|---|
| `ACTIVE` | Still in the market |
| `WINNER` / `LOSER` | Settled outcome |
| `PLACED` | Placed (place markets) |
| `REMOVED` | Scratched or withdrawn |
| `HIDDEN` | Hidden (for example, in some market types) |

!!! note "Scratchings"
    When a runner is removed, a **reduction factor** is applied to the remaining runners' prices. This changes the market and any unmatched or matched bets on it. Handle `REMOVED` runners explicitly in any automation. See the [Golden Rules of Automation](../tutorials/goldenRulesOfAutomation.md).

### Prices in the book

For each runner, `runner.ex` contains the order book:

| Field | Meaning |
|---|---|
| `available_to_back` | Offers you can back at, best price first |
| `available_to_lay` | Offers you can lay at, best price first |
| `traded_volume` | Matched volume at each price (only if you request `EX_TRADED`) |

Other runner fields:

| Field | Meaning |
|---|---|
| `last_price_traded` | The most recent matched price |
| `total_matched` | Total matched on the runner |
| `sp.near_price` / `sp.far_price` | BSP projections |
| `sp.actual_sp` | Final BSP, once known |

!!! tip "Back and lay are from the customer's view"
    `available_to_back` shows prices you can **back** at, which are offers laid by other customers. The best back price is the **highest** one. `available_to_lay` shows prices you can **lay** at, and the best lay price is the **lowest**.

### Price projections (what the book returns)

| `price_data` option | Returns | Weight |
|---|---|---|
| `EX_BEST_OFFERS` | Best few back and lay prices | Light |
| `EX_ALL_OFFERS` | The full ladder | Heavy |
| `EX_TRADED` | Volume matched at each price | Heavy |
| `SP_AVAILABLE` / `SP_TRADED` | BSP data | Medium |

Start with `EX_BEST_OFFERS`. Request heavier data only when your strategy needs it.

---

## The price ladder and ticks

Prices can only be certain values. The gap between valid prices (the **tick size**) widens as odds get longer:

| Price range | Tick size |
|---|---|
| 1.01 to 2.00 | 0.01 |
| 2.00 to 3.00 | 0.02 |
| 3.00 to 4.00 | 0.05 |
| 4.00 to 6.00 | 0.1 |
| 6.00 to 10.00 | 0.2 |
| 10.00 to 20.00 | 0.5 |
| 20.00 to 30.00 | 1 |
| 30.00 to 50.00 | 2 |
| 50.00 to 100.00 | 5 |
| 100.00 to 1000.00 | 10 |

The minimum price is 1.01 and the maximum is 1000. A price that is not on the ladder is rejected (see [Placing orders](apiPlacingOrders.md)).

`betfairlightweight` includes helpers:

```python
from betfairlightweight.utils import price_check, make_tick_ladder  # check exact names in your version
```

!!! note "Fuzzy: helper names"
    Utility function names differ between library versions. If the import fails, write a small ladder function from the table above, or check your installed version's documentation.

---

## Racing specifics

| Concept | Detail |
|---|---|
| Event | A meeting. `event.venue` gives the track, and `event.country_code` the country (for example `AU`). |
| Market | One race. Market names look like `R4 1200m Mdn`, which includes the race number and distance. |
| Runner name | Often prefixed with the saddlecloth or box number (for example `3. Horse Name`). |
| Withdrawn runners | Appear in the catalogue with status `REMOVED` in the book. |
| Reserve runners (greyhounds) | Can enter the market late. See [How to Automate - Part 4](../tutorials/How_to_Automate_4.md). |
| Place markets | Separate markets with their own `marketId`. The number of places depends on field size and market type. |
| BSP | Betfair Starting Price. A market can take BSP orders until the off. |

---

## Common patterns

### "Find today's AU thoroughbred win markets"

```python
import datetime

now = datetime.datetime.utcnow()
filt = filters.market_filter(
    event_type_ids=["7"],
    market_countries=["AU"],
    market_type_codes=["WIN"],
    market_start_time={
        "from": now.strftime("%Y-%m-%dT%TZ"),
        "to": (now + datetime.timedelta(hours=24)).strftime("%Y-%m-%dT%TZ"),
    },
)
```

Times in filters are **UTC**. Convert to Australian time for display only.

### "Find markets for one venue"

Filter on `venues=["Flemington"]` (use the exact name returned by the catalogue).

### "Get everything for one event"

Filter on `event_ids=["<eventId>"]` to list all markets inside it.

---

## Common mistakes

| Mistake | Fix |
|---|---|
| Converting `marketId` to a float | Keep it as a string |
| Looking for names in `listMarketBook` | Join to the catalogue |
| Calling `listMarketCatalogue` in every loop | Cache it |
| Comparing runners by name | Use `selection_id` |
| Using local time in filters | Use UTC |
| Ignoring `REMOVED` runners | Check `runner.status` |
| Requesting `EX_ALL_OFFERS` for many markets | Use `EX_BEST_OFFERS` and batch |
| Treating "best back" as the lowest number | Best back is the highest, best lay is the lowest |

---

## Summary

- The hierarchy is **event type → competition → event → market → runner**.
- Racing has no competition level, and each race is a market.
- **Catalogue = what the market is. Book = what it is doing.** You usually need both.
- Identify runners with `selection_id` (plus `handicap` where relevant), always within a `marketId`.
- Prices live on a fixed ladder with widening ticks.

## Where to go next

1. [Placing, replacing and cancelling orders](apiPlacingOrders.md)
2. [Streaming API fundamentals](apiStreamingFundamentals.md)
3. [Python API tutorial](apiPythontutorial.md)
4. [Troubleshooting the Betfair API](apiTroubleshooting.md)