# Streaming API fundamentals

Most of this site's automation tutorials use the **Streaming API** through Flumine, but few explain what it is. This article covers the core ideas so you know what your tools are doing, and can debug them when something goes wrong.

!!! info "Prerequisites"
    A working login and an understanding of markets and runners: [your first 60 minutes](firstSixtyMinutes.md) and [Understanding the data model](apiDataModel.md).

---

## Polling vs streaming

| | Polling (`listMarketBook`) | Streaming |
|---|---|---|
| How it works | You ask, Betfair answers | Betfair pushes changes to you |
| Latency | Depends on how often you poll | Low, updates arrive as they happen |
| Efficiency | Wasteful, most responses are unchanged | Efficient, only changes are sent |
| Data limits | Request weight limits | Subscription limits instead |
| Complexity | Simple | More moving parts |
| Best for | Occasional lookups, scripts, account queries | Live prices, bots, order tracking |

!!! tip "Rule of thumb"
    If you are calling `listMarketBook` in a loop to watch prices, switch to streaming. Keep using the polling API for one-off lookups, the catalogue, and placing orders (orders are always placed through the betting API, not the stream).

**Fuzzy:** whether the delayed app key can use the Streaming API, and what data it receives, should be confirmed in the official documentation.

---

## How the stream works

```mermaid
sequenceDiagram
    participant C as Your client
    participant S as Stream server
    C->>S: TLS socket connect
    S-->>C: connection (connectionId)
    C->>S: authentication (app key, session token)
    S-->>C: status SUCCESS
    C->>S: marketSubscription (filter, data fields)
    S-->>C: mcm SUB_IMAGE (full snapshot)
    loop while subscribed
        S-->>C: mcm updates (changes only)
        S-->>C: heartbeat if quiet
    end
```

1. You open a **persistent TLS socket**. It is not HTTP.
2. Each message is a line of **JSON**, ending in a newline.
3. You **authenticate**, then **subscribe**.
4. You get a **full image** first, then **deltas** (changes only).
5. When nothing changes, you get **heartbeats**, so you know the connection is alive.

---

## The messages

### Client to server

```json
{"op": "authentication", "id": 1, "appKey": "<APP_KEY>", "session": "<SESSION_TOKEN>"}
{"op": "marketSubscription", "id": 2,
 "marketFilter": {"marketIds": ["1.234567890"]},
 "marketDataFilter": {"fields": ["EX_BEST_OFFERS", "EX_MARKET_DEF"], "ladderLevels": 3},
 "conflateMs": 250, "heartbeatMs": 5000}
```

!!! warning "Keep the app key and session out of your logs"
    The authentication message contains secrets. Never log it in full.

### Server to client

| `op` | Meaning |
|---|---|
| `connection` | Socket opened, gives a `connectionId` |
| `status` | Result of your request (`SUCCESS` or an error) |
| `mcm` | **M**arket **c**hange **m**essage, the data |
| `ocm` | **O**rder **c**hange **m**essage (if you subscribed to orders) |

### Inside an `mcm`

| Field | Meaning |
|---|---|
| `ct` | Change type: `SUB_IMAGE` (initial snapshot), `RESUB_DELTA` (resumed), `HEARTBEAT` |
| `clk` | Position token, used to resume |
| `initialClk` | Position token for the whole subscription |
| `pt` | Publish time (epoch ms) |
| `mc` | List of market changes |

Inside each market change (`mc`):

| Field | Meaning |
|---|---|
| `id` | Market ID |
| `img` | If `true`, **replace** your stored copy of this market with this message |
| `marketDefinition` | Status, in-play flag, runner statuses, market type and more |
| `rc` | Runner changes: prices, traded volume, last traded price, BSP |
| `tv` | Total volume traded in the market |

!!! note "Deltas are changes, not state"
    A runner change contains only the prices that moved. You must **apply** it to your stored copy of the market. A level with size `0` means **remove that price**.

---

## Subscriptions: filters and data fields

### Market filter (which markets)

| Field | Use |
|---|---|
| `marketIds` | Specific markets |
| `eventTypeIds` | A sport, such as `["7"]` for horse racing |
| `countryCodes` | For example `["AU"]` |
| `marketTypes` | For example `["WIN"]` |
| `venues` | Specific tracks |
| `bspMarket` | Only markets with BSP |
| `turnInPlayEnabled` | Only markets that go in-play |

### Market data filter (what data)

| Field | Gives you |
|---|---|
| `EX_BEST_OFFERS` | Best prices (combined with `ladderLevels`) |
| `EX_ALL_OFFERS` | The whole ladder |
| `EX_TRADED` | Volume at each price |
| `EX_TRADED_VOL` | Traded volume totals |
| `EX_LTP` | Last traded price |
| `EX_MARKET_DEF` | Market definition (status, runners, in-play) |
| `SP_TRADED` / `SP_PROJECTED` | BSP data |

Ask for as little as you need. More fields mean more bandwidth and more processing.

!!! note "Fuzzy: subscription limits"
    There are limits on how many markets one subscription can cover and how many connections you can open. Check the official documentation for the current numbers before designing a bot that watches the whole day.

---

## Conflation and heartbeats

| Setting | Default | Meaning |
|---|---|---|
| `conflateMs` | None (every change) | Batch changes into one message per interval. Larger numbers mean fewer, bigger messages and more delay. |
| `heartbeatMs` | A few seconds | How often you receive a heartbeat when nothing else is sent. |

**Fuzzy:** the allowed ranges and defaults are in the official documentation.

!!! tip "Choosing conflation"
    - Betting on pre-race prices: moderate conflation (for example hundreds of milliseconds to a second) is often fine.
    - Latency-sensitive strategies: little or no conflation, but be ready to process a lot of data.
    - Recording data: no conflation if you want a full history.

### Detecting a stale connection

If you stop receiving anything, including heartbeats, the connection is dead even if the socket looks open. Track the time of the last message and reconnect if it exceeds a few multiples of your heartbeat interval.

---

## Staying in sync: the market cache

The stream sends snapshots and changes. Your client must build and maintain a **cache** of every market:

```mermaid
flowchart LR
    A[Message arrives] --> B{img true or SUB_IMAGE?}
    B -->|Yes| C[Replace market in cache]
    B -->|No| D[Apply delta to cached market]
    C --> E[Cache = current market state]
    D --> E
    E --> F[Your strategy reads the cache]
```

If you get this wrong, your prices drift from reality without any error. That is why most people use a library that does this for them (`betfairlightweight`, Flumine, or `betfair_data`).

### Measuring latency

Compare your clock to the publish time (`pt`) on each message:

```python
import time
latency_ms = time.time() * 1000 - message["pt"]
```

A growing latency means your processing is falling behind. Slow down your processing, increase conflation, or reduce what you subscribe to. **Fuzzy:** clocks differ between machines, so treat small absolute values with caution and watch the trend.

---

## Using the stream with betfairlightweight

```python
import os
import queue
import threading
import betfairlightweight
from betfairlightweight import filters

trading = betfairlightweight.APIClient(
    username=os.environ["BF_USERNAME"],
    password=os.environ["BF_PASSWORD"],
    app_key=os.environ["BF_APP_KEY"],
    certs=os.path.expanduser("~/betfair-certs"),
    locale="australia",
)
trading.login()

output_queue = queue.Queue()
listener = betfairlightweight.StreamListener(output_queue=output_queue)
stream = trading.streaming.create_stream(listener=listener)

market_filter = filters.streaming_market_filter(
    event_type_ids=["7"],
    country_codes=["AU"],
    market_types=["WIN"],
)
market_data_filter = filters.streaming_market_data_filter(
    fields=["EX_BEST_OFFERS", "EX_MARKET_DEF"],
    ladder_levels=3,
)

stream.subscribe_to_markets(
    market_filter=market_filter,
    market_data_filter=market_data_filter,
    conflate_ms=500,
)

# stream.start() blocks, so run it in a background thread
thread = threading.Thread(target=stream.start, daemon=True)
thread.start()

try:
    while True:
        market_books = output_queue.get()          # a list of MarketBook objects
        for book in market_books:
            best = {
                r.selection_id: (r.ex.available_to_back[0]["price"] if r.ex.available_to_back else None)
                for r in book.runners
            }
            print(book.market_id, book.status, best)
except KeyboardInterrupt:
    stream.stop()
    trading.logout()
```

!!! note "Fuzzy: library API details"
    Method names, how `start()` blocks, and the structure of price entries differ between `betfairlightweight` versions. Check the documentation for the version you install, and test with a short run before building on this.

Items in `output_queue` are `MarketBook` objects, the same shape as `listMarketBook` returns, so your analysis code can often be reused.

### Order stream

You can also stream **your own orders**, so you learn about matches and cancellations immediately rather than polling `list_current_orders`:

```python
stream.subscribe_to_orders()  # check the exact call for your library version
```

Flumine uses both streams under the hood and keeps its own order state in sync.

---

## Reconnection and resubscription

Connections drop. Plan for it.

| Situation | What to do |
|---|---|
| Socket closed or heartbeat stops | Reconnect, authenticate again, resubscribe |
| Session expired | Log in again, then reconnect |
| Reconnect quickly after a short drop | Resubscribe with the stored `initialClk` and `clk` to receive only what you missed |
| Reconnect after a long gap, or the resume is rejected | Subscribe from scratch and rebuild the cache from fresh images |

```mermaid
flowchart TD
    A[Connection lost] --> B[Log in again if needed]
    B --> C{Have initialClk and clk, and a short gap?}
    C -->|Yes| D[Resubscribe with clocks]
    C -->|No| E[Fresh subscription]
    D --> F[Rebuild or patch cache]
    E --> F
```

!!! warning "While disconnected you are blind"
    Your orders still exist on the Exchange and can still be matched. Use **lapse** persistence and a kill switch when you are learning, and reconcile with `list_current_orders` after any reconnect. See [Placing, replacing and cancelling orders](apiPlacingOrders.md).

Use exponential back-off between reconnect attempts, and never loop rapidly on a failed authentication, because repeated failures can lock your account.

---

## Common problems

| Symptom | Likely cause |
|---|---|
| Authentication fails | Invalid or expired session, or wrong app key. See [Troubleshooting](apiTroubleshooting.md). |
| Connected, but no data | Filter matches no markets, or markets haven't opened yet |
| Prices look wrong over time | Deltas not applied correctly, or `img` snapshots ignored |
| Latency keeps growing | Your processing is slower than the message rate |
| Connection drops at the same time each day | Session expiry. Add keep-alive and re-login. |
| Too many connections or subscriptions error | You are over a connection or subscription limit. **Fuzzy:** check current limits. |
| Memory grows without bound | You never remove closed markets from the cache |

!!! tip "Clean up closed markets"
    Remove markets from your cache once they are `CLOSED`. Long-running bots that never do this slowly run out of memory.

---

## Summary

- Streaming is a **persistent socket** that **pushes** a snapshot and then **changes**.
- You must maintain a **cache** by applying deltas. `img` means replace.
- Tune with **filters, data fields, conflation and heartbeats**.
- Always plan for **reconnection** and reconcile your orders afterwards.
- Orders are **placed through the betting API**, never over the stream.
- Most people should use a library, but you should understand what it does.

## Where to go next

1. [How to Automate - Part 1](../tutorials/How_to_Automate_1.md): Flumine manages the stream, cache and orders for you.
2. [Making Sense of the Stream Files](../data/historicStreamFiles.md): the recorded historic data uses the same message format.
3. [Placing, replacing and cancelling orders](apiPlacingOrders.md)
4. [Golden Rules of Automation](../tutorials/goldenRulesOfAutomation.md)

!!! warning "Review before relying on this"
    This article is educational and is not legal, financial or compliance advice. Confirm message formats, limits, key eligibility and library behaviour against the official Betfair developer documentation.
