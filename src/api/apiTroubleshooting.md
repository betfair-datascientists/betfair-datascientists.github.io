# Troubleshooting the Betfair API

When something fails, Betfair usually tells you why. The trick is knowing where to look. This page is an error decoder, organised by when the error occurs.

!!! warning "Don't share secrets when asking for help"
    When you post an error to a forum, Discord or an email, remove your username, password, app key, session token and any certificate contents first. The error code and message are normally all anyone needs.

---

## Step 1: Work out where the failure is

```mermaid
flowchart TD
    A[Something failed] --> B{Did login succeed?}
    B -->|No| C[Section 1: Login errors]
    B -->|Yes| D{Did the API call return an error?}
    D -->|Yes| E[Section 2: API errors]
    D -->|No| F{Is the result empty or wrong?}
    F -->|Yes| G[Section 3: Empty or unexpected results]
    F -->|No| H[Section 4: Network and certificate problems]
```

---

## 1. Login errors

Login responses contain a status or error string. Interactive login returns `status` and `error`. Certificate login returns `loginStatus`.

| Error | Likely cause | What to do |
|---|---|---|
| `INVALID_USERNAME_OR_PASSWORD` | Wrong credentials, or special characters mangled by your shell | Test the same credentials on the website. Check the environment variables are set in the same terminal. |
| `ACCOUNT_NOW_LOCKED` / `ACCOUNT_ALREADY_LOCKED` | Too many failed attempts | Stop your script, then unlock via the website or Customer Service. Don't retry in a loop. |
| `CERT_AUTH_REQUIRED` | Account requires certificate login | Use [certificate login](apiAccessMap.md). |
| `ACCOUNT_PENDING_PASSWORD_CHANGE` | Password must be reset | Log in on the website and change it. |
| `TEMPORARY_BAN_TOO_MANY_REQUESTS` | More than 100 login requests in 60 seconds | Wait 20 minutes before logging in again |
| `SUSPENDED` / `CLOSED` / `SELF_EXCLUDED` | Account is restricted | Contact Customer Service. This isn't an API fault. |
| `BETTING_RESTRICTED_LOCATION` | Login from a location the service does not allow | See *Restricted location* below. | 
| `ACTIONS_REQUIRED` | Annual deposit limit reminder needs checking | Login to the website and action the reminder |

!!! tip "Never loop on a login failure"
    A bot that retries a bad password every few seconds will lock your account. Cap retries and add a delay, then alert a human.

### Restricted location

Login is checked against your IP address location. Common triggers:

- Running from a VPN or proxy
- Running from a cloud server in a region the service does not accept
- Travelling overseas

Check your IP address location at [Maxmind](https://www.maxmind.com/en/geoip-web-services-demo)

Only **Australia**, **New Zealand**, **Ireland**, **UK** and **Finland** are valid for Australian residents

---

## 2. API errors (you are logged in)

API errors come back with an error code, often nested inside a `data` or `detail` structure. With `betfairlightweight` they surface as exceptions such as `APIError`.

### Authentication and key errors

| Error | Meaning | Fix |
|---|---|---|
| `NO_APP_KEY` | No `X-Application` header | Add your app key. |
| `INVALID_APP_KEY` | App key not recognised | Check for typos or trailing spaces. Check you are using the key from `createDeveloperAppKeys`, and the right one (delayed or live). |
| `NO_SESSION` | No `X-Authentication` header | Log in first and pass the token. |
| `INVALID_SESSION_INFORMATION` | Session expired or was invalidated | Log in again. Add keep-alive and re-login logic to long-running bots. |
| `ACCESS_DENIED` | Not permitted to use that function or data | Check key type and account status. Delayed keys created before 2020 will return this error when attempting to place a bet (contact Betfair to have betting enabled on your delayed key)

!!! example "Session expiry pattern"
    ```python
    import betfairlightweight
    from betfairlightweight.exceptions import APIError

    def safe_call(trading, func, *args, **kwargs):
        try:
            return func(*args, **kwargs)
        except APIError as e:
            if "INVALID_SESSION_INFORMATION" in str(e) or "NO_SESSION" in str(e):
                trading.login()  # or login_interactive()
                return func(*args, **kwargs)
            raise
    ```

### Request size and rate errors

| Error | Meaning | Fix |
|---|---|---|
| `TOO_MUCH_DATA` | Your request asks for too much data at once | See below. |
| `TOO_MANY_REQUESTS` | You are sending requests too fast | Slow down and back off. Consider the Streaming API for live prices. |
| `SERVICE_BUSY` | Service temporarily overloaded | Wait, then retry with exponential back-off. |
| `UNEXPECTED_ERROR` | Server-side or malformed request | Retry once. If it persists, simplify the request and check the input. |
| `INVALID_INPUT_DATA` | A parameter is wrong | Check IDs, enum spellings and date formats. |

#### Fixing `TOO_MUCH_DATA`

`listMarketBook` is the usual culprit. Each request is limited by a "weight" that depends on how many markets you ask for and how much price data you request for each.

- Request **fewer markets per call** and batch them.
- Ask for less price data. `EX_BEST_OFFERS` is much lighter than `EX_ALL_OFFERS`.
- Don't request `EX_TRADED` or `SP_TRADED` unless you need them.
- Avoid requesting unneeded fields such as order or match projections.

```python
def batched(items, n):
    for i in range(0, len(items), n):
        yield items[i:i + n]

for ids in batched(market_ids, 5):
    books = trading.betting.list_market_book(
        market_ids=ids,
        price_projection=filters.price_projection(price_data=["EX_BEST_OFFERS"]),
    )
```

The weight limits **per** market_id are assigned through the price projection parameter and are:

|Parameter|Points|
|--------------|---|
| Null | 2 |
|SP_AVAILABLE|3|
|SP_TRADED|7|
|EX_BEST_OFFERS|5|
|EX_ALL_OFFERS|17|
|EX_TRADED|17|
|EX_BEST_OFFERS + EX_TRADED|20|
|EX_ALL_OFFERS + EX_TRADED|32|

!!! tip
    **sum(weight) + count(market_id)** must not exceed 200 points

#### Fixing `TOO_MANY_REQUESTS`

- Poll less often. For live prices, polling every second across many markets is wasteful and likely to be throttled.
- Cache catalogue data. Names, venues and runners don't change, so call `listMarketCatalogue` once, not on every loop.
- Use the Streaming API for real-time prices where possible.
- Add a back-off:

```python
import time, random

def with_backoff(func, retries=5):
    delay = 1
    for attempt in range(retries):
        try:
            return func()
        except Exception as e:
            if attempt == retries - 1:
                raise
            time.sleep(delay + random.random())
            delay *= 2
```

---

## 3. Empty or unexpected results

No error, but the data isn't what you expected.

| Symptom | Likely cause | Fix |
|---|---|---|
| `list_market_catalogue` returns an empty list | Your filter matches nothing | Widen the time window. Check `event_type_ids`, `market_countries` and `market_type_codes`. Times must be UTC. |
| Fewer races than the website shows | Filter too narrow, or races not yet loaded | Remove filters one at a time to find the one that excludes them. |
| Prices look old | You are using a **delayed** key | This is expected. Use the live key for current prices. |
| `available_to_back` is empty | Nobody has offered at that point, or the market is closed or suspended | Check `book.status` and `runner.status`. |
| Runner names missing in `list_market_book` | `listMarketBook` doesn't return names | Join to the catalogue on `selection_id`. |
| Times are 10 or 11 hours off | UTC versus Australian local time | Convert with a timezone-aware library. |
| `market_count` doesn't match what you can see | Markets open and close constantly | Counts are a snapshot. |
| Runner missing from a race | Scratched (`REMOVED`) | Check `runner.status`. |

### Handy debugging checklist

```python
print(book.status)                 # OPEN, SUSPENDED, CLOSED
print(book.inplay)                 # True or False
print(book.total_matched)          # liquidity check
for r in book.runners:
    print(r.selection_id, r.status)  # ACTIVE, REMOVED, WINNER, LOSER...
```

---

## 4. Network and certificate problems

### Certificate problems

| Symptom | Likely cause | Fix |
|---|---|---|
| SSL or certificate error on login | Wrong file path, or the key doesn't match the cert | Make sure the `.crt` and `.key` came from the same creation run. |
| Login says the certificate is not recognised (**Fuzzy** exact wording) | The `.crt` was not uploaded, or an old one was uploaded | Upload the current `.crt` to *Automated Betting Program Access* in your account. |
| `FileNotFoundError` | `certs` folder wrong | Use an absolute path and check the filenames end in `.crt` and `.key`. |
| Worked before, stopped now | Certificate expired | Create a new certificate and upload it. Add a calendar reminder. |
| Windows path issues | Backslashes or spaces in the path | Use raw strings, forward slashes, or `os.path.join`. |

Quick check with OpenSSL that the certificate and key belong together (the two output hashes should be identical):

```bash
openssl x509 -noout -modulus -in client-2048.crt | openssl md5
openssl rsa  -noout -modulus -in client-2048.key | openssl md5
```

### Connectivity problems

| Symptom | Likely cause | Fix |
|---|---|---|
| Timeouts | Network or service slowness | Set a timeout, retry with back-off. |
| Connection refused or resets | Firewall, proxy, or VPN | Test from another network. Check corporate proxies. |
| Works locally but not on a server | Location restriction or outbound firewall | See *Restricted location* and check outbound rules. |
| Intermittent failures | Transient service issues | Build in retries and alerting. |

---

## 5. Tools for diagnosing

- **API-NG Visualisers**: try the same call by hand with the same app key and session. If it works there but not in your code, the problem is in your code.
- **Logging**: log request parameters (not credentials) and full error responses.
- **Minimal reproduction**: strip the problem to a few lines before asking for help.

```python
import logging
logging.basicConfig(level=logging.INFO)
logging.getLogger("betfairlightweight").setLevel(logging.DEBUG)
```

!!! danger "Check your logs for secrets"
    Debug logging can include headers. Make sure session tokens and app keys are not written to log files you share.

---

## 6. Asking for help

Include:

1. What you were trying to do
2. The exact error code and message, with secrets removed
3. Whether you are using the delayed or live key
4. Interactive or certificate login
5. Library and version (`pip show betfairlightweight`)
6. A minimal code sample

Where to ask:

- **Australian customers:** automation@betfair.com.au
- **Community:** the "betfair quants" Discord linked from the site
- **Official documentation and developer forum:** see [API resources](apiResources.md)

---

## Quick reference

| Problem | First thing to try |
|---|---|
| Login fails | Test the same credentials on the website |
| `INVALID_APP_KEY` | Re-copy the key, check delayed versus live |
| `INVALID_SESSION_INFORMATION` | Log in again, add keep-alive |
| `TOO_MUCH_DATA` | Fewer markets, lighter price projection |
| `TOO_MANY_REQUESTS` | Poll less, cache, consider streaming |
| Empty results | Loosen filters, check UTC times |
| Stale prices | You are on the delayed key |
| Worked yesterday, fails today | Expired session or certificate |