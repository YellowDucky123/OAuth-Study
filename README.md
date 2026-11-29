# OAuth-Study

A study of the **OAuth 2.0 authorization code flow** against Google's OAuth server, implemented twice:

- **`script.c`**: the low-level version, in C with only POSIX sockets and OpenSSL. It runs its own HTTP server for the redirect, builds the HTTP requests by hand, and performs the TLS handshake and the token exchange itself.
- **`script.py`**: the high-level version, in Python with `requests`, plus a call to the userinfo endpoint with the access token.

The point was to see every step that an OAuth library normally hides.

## The flow

```
 browser                 local app (:8080)              Google
    |  click "google Oauth"    |                           |
    |------------------------->|                           |
    |   open consent URL (client_id, redirect_uri,        |
    |   scope, state)                                     |
    |---------------------------------------------------->|
    |              user signs in and consents             |
    |<----------------------------------------------------|
    |  302 to redirect_uri?code=...&state=...              |
    |------------------------->|                           |
    |                          | check state == sent state |
    |                          | POST /token over TLS      |
    |                          | (code, client_id,         |
    |                          |  client_secret)           |
    |                          |-------------------------->|
    |                          |   access + refresh token  |
    |                          |<--------------------------|
```

1. **Authorization request.** The app builds the consent URL with `response_type=code`, the scopes, `access_type=offline` (to get a refresh token), `prompt=consent` and a `state` value, then opens it in the browser.
2. **Redirect.** Google sends the browser back to `redirect_uri` with `code` and `state` in the query string. The app's own listener parses them.
3. **CSRF check.** The returned `state` must match the one the app sent. The C version stops on a mismatch.
4. **Token exchange.** The app POSTs `grant_type=authorization_code` with the code and client credentials to `oauth2.googleapis.com/token`, form-encoded. The C version opens the TCP connection, does the OpenSSL handshake and writes the raw HTTP request itself.
5. **Using the token** (Python): `GET /oauth2/v3/userinfo` with `Authorization: Bearer <access_token>`.

## What each file does

| File | What it is |
|---|---|
| `script.c` | C implementation: socket server on `localhost:8080`, `select()` with a timeout, query-string parsing, state check, TLS token request with OpenSSL |
| `script.py` | Python implementation (`email` and `profile` scopes) with the userinfo call |
| `front/oauth/` | Minimal React page with a button that starts the C flow (`/OAuth2`) |
| `linkedlist/` | Linked list used to hold the parsed query parameters |
| `makefile` | Builds `script.c` (links `-lssl -lcrypto`) |
| `test.c` | OpenSSL SHA-256 sanity check |

## Run it

C version (Linux/WSL, needs `libssl-dev`):

```bash
make
./script
# then open http://localhost:8080/OAuth2, or use the React button:
cd front/oauth && npm install && npm start
```

The C version opens the browser with `wslview`, so it expects WSL. On plain Linux, change that call to `xdg-open`.

Python version:

```bash
pip install requests
python3 script.py      # reads secrets.json
```

The OAuth client credentials in this repo are committed on purpose, as part of the study.

## What I learned / would do differently

- **`state` must be unpredictable, and a mismatch must stop the flow.** The Python version uses SHA-256 of `os.urandom` but only prints a warning on a mismatch. The C version stops on a mismatch but uses `rand()`, which an attacker could predict. A real app needs both: a CSPRNG (`RAND_bytes`) and a hard failure.
- **PKCE.** Today the recommended way for native apps is the authorization code flow with PKCE (`code_challenge` / `code_verifier`), not a client secret. That's the next step for this repo.
- **Certificate checks.** The C client completes the TLS handshake but doesn't verify the server's certificate or hostname. With OpenSSL you have to turn these on yourself (`SSL_CTX_set_verify`, `SSL_set1_host`).
- **Parsing.** Query parameters aren't URL-decoded, and the token response is printed, not parsed as JSON.
