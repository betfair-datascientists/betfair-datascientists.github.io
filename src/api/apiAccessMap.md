# API access map: app keys, certificates and login

Getting access to the Betfair API involves three separate things that people often mix up:

1. **An app key**: identifies your application.
2. **A session token**: proves who you are for a period of time.
3. **A login method**: how you obtain that session token.

This page explains how they fit together and helps you pick the right path.

!!! info "New here?"
    Start with [your first 60 minutes with the Betfair API](firstSixtyMinutes.md), then come back to this page.

---

## The big picture

```mermaid
flowchart LR
    A[Betfair account] --> B[Login]
    B -->|interactive or certificate| C[Session token]
    D[App key: delayed or live] --> E[API request]
    C --> E
    E --> F[Betfair API]
```

Every API request carries **two headers**:

| Header | Value |
|---|---|
| `X-Application` | Your app key |
| `X-Authentication` | Your session token |

If either is missing or wrong, the request is rejected. See [Troubleshooting](apiTroubleshooting.md).

---

## Delayed key vs live key

| | Delayed key | Live key |
|---|---|---|
| Purpose | Learning and development | Production use |
| Market data | Delayed | Real-time |
| How to get it | Created yourself with `createDeveloperAppKeys` | Request activation via the web form |
| Typical user | Everyone, at the start | Bots going live |

Steps to get each key are in [How to access the Betfair API](apiappkey.md).

!!! tip "Recommended approach"
    Build and test everything with the delayed key. Once your code runs reliably, request the live key and switch the app key in your configuration. Nothing else in your code should need to change.

---

## Login methods compared

| | Interactive login | Certificate login (non-interactive) |
|---|---|---|
| Credentials needed | Username and password | Username, password **and** a client certificate |
| Setup effort | Minimal | One-off certificate creation and upload |
| Typical use | Exploring, scripts you run by hand | Bots and scheduled jobs |
| Security | Password travels with each login | Adds certificate-based authentication |
| Works unattended | Sometimes | Yes (recommended) |


### Decision guide

```mermaid
flowchart TD
    Q1{Will your code run unattended?}
    Q1 -->|Yes| CERT[Use certificate login]
    Q1 -->|No| Q2{Just exploring or learning?}
    Q2 -->|Yes| INT[Use interactive login]
    Q2 -->|No| CERT
```

If in doubt, use certificate login. It is the better long-term habit.

---

## Option A: Interactive login

Using `betfairlightweight`:

```python
import os
import betfairlightweight

trading = betfairlightweight.APIClient(
    username=os.environ["BF_USERNAME"],
    password=os.environ["BF_PASSWORD"],
    app_key=os.environ["BF_APP_KEY"]
)
trading.login_interactive()
```

Using plain `requests`, to show what is happening underneath:

```python
import os
import requests

resp = requests.post(
    "https://identitysso.betfair.com.au/api/login",
    data={"username": os.environ["BF_USERNAME"], "password": os.environ["BF_PASSWORD"]},
    headers={"X-Application": os.environ["BF_APP_KEY"], "Accept": "application/json"},
    timeout=15,
)
body = resp.json()
print(body["status"], body.get("error"))
session_token = body.get("token")
```

---

## Option B: Certificate login

You create a certificate once, upload the public part to your Betfair account, then use the private key whenever you log in.

### Setup summary

1. Create a private key, a certificate signing request (CSR) and a self-signed certificate. See [Creating certificates with OpenSSL](apiCertificatesOpenSSL.md) (Windows) or the macOS/Linux commands below.
2. Upload the `.crt` file in your Betfair account under *Automated Betting Program Access*.
3. Keep the `.key` file private. Never upload or share it.
4. Point your client at the certificate files.

### macOS / Linux certificate creation

```bash
mkdir -p ~/betfair-certs && cd ~/betfair-certs

# 1. Private key
openssl genrsa -out client-2048.key 2048

# 2. Certificate signing request (answer the prompts; values are not critical)
openssl req -new -config /etc/ssl/openssl.cnf -key client-2048.key -out client-2048.csr

# 3. Self-signed certificate, valid for 365 days
openssl x509 -req -days 365 -in client-2048.csr -signkey client-2048.key -out client-2048.crt \
  -extfile <(printf "extendedKeyUsage=clientAuth")
```

!!! note "OpenSSL config path"
    The location of `openssl.cnf` varies between systems (for example `/etc/ssl/openssl.cnf`, or a Homebrew path on macOS). If the command fails, locate yours with `openssl version -d`. If the certificate is rejected on upload, check the `clientAuth` extended key usage and the current requirements in the official documentation.

!!! warning "Certificate expiry"
    Self-signed certificates expire. Put a reminder in your calendar a few weeks before the expiry date, because a bot with an expired certificate stops being able to log in.

### Using the certificate with betfairlightweight

`betfairlightweight` looks for `.crt` and `.key` files in the folder you give it:

```python
import os
import betfairlightweight

trading = betfairlightweight.APIClient(
    username=os.environ["BF_USERNAME"],
    password=os.environ["BF_PASSWORD"],
    app_key=os.environ["BF_APP_KEY"],
    certs=os.path.expanduser("~/betfair-certs")
)
trading.login()  # certificate login
```

### Using the certificate with plain requests

```python
import os
import requests

cert_dir = os.path.expanduser("~/betfair-certs")
resp = requests.post(
    "https://identitysso-cert.betfair.com.au/api/certlogin",
    data={"username": os.environ["BF_USERNAME"], "password": os.environ["BF_PASSWORD"]},
    cert=(os.path.join(cert_dir, "client-2048.crt"), os.path.join(cert_dir, "client-2048.key")),
    headers={"X-Application": os.environ["BF_APP_KEY"]},
    timeout=15,
)
body = resp.json()
print(body["loginStatus"])
session_token = body.get("sessionToken")
```

A successful certificate login returns `"loginStatus": "SUCCESS"`.

---

## Keeping your session alive

Session tokens expire. A long-running bot should:

- Refresh the session periodically with the keep-alive call.
- Re-login if keep-alive fails or a request returns a session error.
- Never log or print the session token.

```python
# betfairlightweight
trading.keep_alive()
```

!!! note "Session Length"
    The length of a session for Australian accounts is 12 hours. A safe pattern is to keep the session alive on a schedule well inside the stated limit, and to re-login on any session error.

---

## Where to store secrets

| Do | Don't |
|---|---|
| Environment variables | Hard-code keys in scripts |
| A secrets manager (Azure Key Vault, AWS Secrets Manager) for deployed bots | Commit `.env` files or `.key` files to Git |
| Restrict file permissions on `.key` files | Email or chat keys and certificates |
| Rotate if you think something leaked | Share your app key or password with other people |

If you believe a key, password or certificate has been exposed, change your password, remove the certificate from your account, and create a new one.

---

## Common access questions

**Can I use one app key for several bots?**
Generally yes, but there is a limit to the number of concurrent connections that can be used. 

**Do I need a different key for the R package?**
No. The app key identifies your application and works with any client library.

**Can I log in from a cloud server?**
Login is subject to location checks. See *Restricted location* in [Troubleshooting](apiTroubleshooting.md), and check the official documentation on where you can connect from.

**Who do I contact for help with live key activation or PRO data access?**
Australian customers can email automation@betfair.com.au.

---

## Summary

| Question | Answer |
|---|---|
| Which key first? | Delayed key |
| Which login first? | Interactive |
| Which login for a bot? | Certificate |
| Where do secrets live? | Environment variables or a secrets manager |
| What if it fails? | [Troubleshooting](apiTroubleshooting.md) |