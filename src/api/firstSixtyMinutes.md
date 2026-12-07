# Start here: your first 60 minutes with the Betfair API

This guide takes you from "I have a Betfair account" to "I have made a successful API call", using one checklist. It is deliberately short. Each step links to a deeper article when you need more detail.

!!! info "What you will have at the end"
    - An application key (app key)
    - A working login, either interactive or certificate-based
    - A successful call that lists the sports available on the Exchange
    - A clear idea of where to go next

!!! warning "Never share credentials"
    Your username, password, app key, session token and certificate private key are all secrets. Don't paste them into chat tools, forums, tickets or screenshots, and don't commit them to Git. This guide stores them in environment variables.

---

## Before you start (5 minutes)

Tick off each item.

- [ ] You have a funded and verified Betfair Australia account (see [Getting Started with Betfair](../gettingStarted/betfairHowTo.md)).
- [ ] You can log in to the Betfair website with your username and password.
- [ ] You have Python 3.9 or later installed. (R users: the [R tutorial](apiRtutorial.md) covers the same ground with `abettor`.)
- [ ] You know you will be calling the API for personal use. If you plan to build a product for other people, speak to the team first at automation@betfair.com.au.

---

## Step 1: Understand the two keys (5 minutes)

Every API request needs an **app key**. You get two:

| Key | Data | Use it for |
|---|---|---|
| **Delayed key** | Market data is delayed | Learning, testing, development |
| **Live key** | Real-time data and full functionality | Production bots |

Create the delayed key first and build against it. Request the live key once your code works.

---

## Step 2: Get your app key (15 minutes)

Follow [Betfair Australia - How to access the Betfair API](apiappkey.md). In summary:

1. Log in to the Betfair website and obtain a session token (SSOID).
2. Open the API-NG Accounts Visualiser and call `createDeveloperAppKeys`.
3. Copy the **delayed** app key from the response.
4. When you are ready, submit the web form to request live key activation.

Store the key in an environment variable (never in your code):

=== "Windows (PowerShell)"

    ```powershell
    setx BF_USERNAME "your-username"
    setx BF_PASSWORD "your-password"
    setx BF_APP_KEY  "your-delayed-app-key"
    ```

    Open a new terminal afterwards so the variables load.

=== "macOS / Linux"

    ```bash
    export BF_USERNAME="your-username"
    export BF_PASSWORD="your-password"
    export BF_APP_KEY="your-delayed-app-key"
    ```

!!! tip
    A `.env` file read with `python-dotenv` also works. Add `.env` to your `.gitignore` before you create it.

---

## Step 3: Choose a login method (5 minutes)

| Method | Effort | Good for |
|---|---|---|
| **Interactive login** (username and password) | Low | First calls, exploring, short scripts |
| **Certificate login** (non-interactive) | Medium | Bots that run unattended |

For your first 60 minutes, use interactive login. When you build a bot, move to certificates using [Creating certificates with OpenSSL](apiCertificatesOpenSSL.md). The [API access map](apiAccessMap.md) compares both in detail.

---

## Step 4: Install a client library (2 minutes)

```bash
pip install betfairlightweight
```

`betfairlightweight` is a thin Python wrapper over the API and is used throughout this site.

---

## Step 5: Make your first call (10 minutes)

Save this as `first_call.py`:

```python
import os
import betfairlightweight

trading = betfairlightweight.APIClient(
    username=os.environ["BF_USERNAME"],
    password=os.environ["BF_PASSWORD"],
    app_key=os.environ["BF_APP_KEY"],
    locale="australia",  # use the Australian login endpoints
)

trading.login_interactive()
print("Logged in. Session token starts with:", trading.session_token[:4] + "...")

# List the sports (event types) available to you
event_types = trading.betting.list_event_types()
for et in event_types:
    print(f"{et.event_type.id:>6}  {et.event_type.name:<30} {et.market_count} markets")

trading.logout()
```

Run it:

```bash
python first_call.py
```

You should see a list including **Horse Racing** (event type ID `7`) and **Greyhound Racing** (`4339`). If you see this, you are connected.

!!! failure "Something went wrong?"
    Match your error message in [Troubleshooting the Betfair API](apiTroubleshooting.md). The most common problems are an incorrect app key, an expired session, and trying to log in from a restricted location.

---

## Step 6: Fetch some real market data (15 minutes)

Now find an upcoming Australian horse race and look at its prices.

```python
import os
import datetime
import betfairlightweight
from betfairlightweight import filters

trading = betfairlightweight.APIClient(
    username=os.environ["BF_USERNAME"],
    password=os.environ["BF_PASSWORD"],
    app_key=os.environ["BF_APP_KEY"],
    locale="australia",
)
trading.login_interactive()

# Win markets for Australian horse racing starting in the next 2 hours
market_filter = filters.market_filter(
    event_type_ids=["7"],
    market_countries=["AU"],
    market_type_codes=["WIN"],
    market_start_time={
        "from": datetime.datetime.utcnow().strftime("%Y-%m-%dT%TZ"),
        "to": (datetime.datetime.utcnow() + datetime.timedelta(hours=2)).strftime("%Y-%m-%dT%TZ"),
    },
)

catalogue = trading.betting.list_market_catalogue(
    filter=market_filter,
    market_projection=["EVENT", "RUNNER_DESCRIPTION", "MARKET_START_TIME"],
    sort="FIRST_TO_START",
    max_results=5,
)

for market in catalogue:
    print(market.market_start_time, market.event.venue, market.market_name, market.market_id)

# Prices for the first market
market_id = catalogue[0].market_id
book = trading.betting.list_market_book(
    market_ids=[market_id],
    price_projection=filters.price_projection(price_data=["EX_BEST_OFFERS"]),
)[0]

names = {r.selection_id: r.runner_name for r in catalogue[0].runners}
for runner in book.runners:
    back = runner.ex.available_to_back[0].price if runner.ex.available_to_back else None
    lay = runner.ex.available_to_lay[0].price if runner.ex.available_to_lay else None
    print(f"{names[runner.selection_id]:<25} back {back}  lay {lay}")

trading.logout()
```

What just happened:

- `list_market_catalogue` returns **descriptive** data: names, venues and start times.
- `list_market_book` returns **live** data: prices, volumes and status.
- Runners are matched between the two using the `selection_id`.

!!! note
    If no markets are returned, there may be no races in your time window. Widen the window or try a different `event_type_ids` value.

---

## Step 7: Know what *not* to do yet (3 minutes)

- **Don't place bets** until you understand orders, liability, and persistence. See the [Python API tutorial](apiPythontutorial.md) and the commission and charges page.
- **Don't poll in a tight loop.** Excessive requests can be throttled and can trigger errors like `TOO_MUCH_DATA`. See [Troubleshooting](apiTroubleshooting.md).
- **Don't hard-code credentials.**
- **Don't treat the delayed key as a trading key.** Prices are not current.

---

## Checklist: where you should be now

- [ ] Delayed app key created and stored securely
- [ ] Interactive login working
- [ ] `list_event_types` returned results
- [ ] A market catalogue and prices were printed

## Where to go next

1. [API access map](apiAccessMap.md): choose between delayed and live keys and set up certificate login for unattended bots.
2. [Python API tutorial](apiPythontutorial.md): orders, market P&L, and account statements.
3. [How to Automate - Part 1](../tutorials/How_to_Automate_1.md): build your first Flumine strategy.
4. [Golden Rules of Automation](../tutorials/goldenRulesOfAutomation.md): read this before going live.
5. Stuck? Email automation@betfair.com.au (Australian customers) or ask in the community Discord.
