---
layout = "guide"
title = "Sessions and accounts"
order = 6
slug = "sessions-and-accounts"
description = "Sessions remember a visitor between requests, and accounts add sign-up, sign-in and password reset."
---

<!-- SPDX-License-Identifier: Apache-2.0 -->

Sessions remember a visitor between requests. Accounts build sign-up, sign-in and password reset on top of them.

## Sessions and write middleware

Build sessions once in `application.pooka` and add their middleware:

```pooka
module main

import hotspur as server
import hotspur/session
import pooka/http

main() {
  let keys = ["a secret of at least thirty-two bytes"]
  let store = session.memory_store()
  let assert Ok(sessions) = session.server(session.local(), keys, store)
  let routes = [
    server.get("/", fn(_request) {
      let assert Ok(Nil) = session.put("visited", "yes")
      http.text(200, "Welcome")
    }),
  ]
  let handle = server.handler(
    server.Application(routes, [sessions.middleware()], [], server.Environment.Test, True)
  )
  assert handle(http.default_request()).header("set-cookie") != None
}
```

Controllers call `session.get`, `put`, `delete`, `clear` and `rotate`.

**Storage.** Choose between the cookie and the server:

- **Signed cookie:** `session.signed(settings, keys)` keeps the values in
  the cookie. They are signed, not encrypted, so the browser can read them.
  Keep them small and not secret. A signed cookie can't be withdrawn
  before it expires.
- **Server-side:** `session.server(settings, keys, store)` keeps the values
  in a store, `session.memory_store()` or `session.sqlite_store(db)`. The
  cookie holds only a signed, random 256-bit ID. Use this for sign-in.

**Sign-in.** With server-side sessions:

- **Sign-in and privilege changes:** call `session.rotate()`. The session
  gets a new ID and the old one stops working.
- **Sign-out:** `session.clear()` deletes the session on the server, so a
  copied cookie is refused at once.
- **Revoking a user:** `sessions.revoke(user)` ends all of that user's
  sessions. The user is found by the `user_id` field; change it with
  `with_user_key`.

**Keys.** `keys_from_env` reads `SECRET_KEY_BASE`, then the
comma-separated `SECRET_KEY_BASE_PREVIOUS`. Sessions are signed with the
first key and accepted with any. A cookie signed with an old key is signed
again with the current one, so keys can rotate without signing anyone out.
Each key needs at least 32 bytes.

**Expiry.** A session ends after `max_age_seconds` without a request. A
server-side session also ends after its lifetime, seven days by default
(`with_lifetime`), however active it is.

**Cookies.** `session.defaults()` uses a `__Host-` cookie: `Secure`,
`HttpOnly`, `SameSite=Lax`, `Path=/`, no `Domain`. Use `session.local()`
for development over plain HTTP. CSRF tokens use a `__Host-` cookie over
HTTPS too, and writes from another origin are refused.

**Channels and live views.** These run before middleware, so they read the
session with `sessions.read(request)` or `sessions.get(request, name)`.
`sessions.topic(request)` names a channel topic that says `ended` when the
session is cleared, rotated or revoked. A live view that follows it can
sign itself out at once; the Mishaps board does this. Expiry publishes
nothing, so guard live views with `sessions.keep_alive` as well.

`session.from_env(settings, variable)` and `session.middleware(settings,
secret)` still build signed-cookie sessions from one secret. Add
`form.ProtectWrites(["/editor/posts"], 65536)` to apply the CSRF checks to
all writes under a route prefix.

## Accounts

`hotspur auth install` adds accounts with email and password. It writes a
migration for the `users` and `sign_in_attempts` tables and wires
`hotspur/accounts` into `application.pooka`, with server-side sessions kept
in the database. Run `hotspur db migrate`, then open `/sign-up`.

The pages are `/sign-up`, `/sign-in`, `/sign-out` (POST),
`/password/forgot` and `/password/reset`. Protect an action with
`auth.required(action)`; strangers go to `/sign-in` and come back after
signing in. Read the signed-in user with `users.current()`.

```pooka
module main

import hotspur/accounts
import pooka/io
import sqliter

send_reset_email(email: String, link: String) -> Result(Nil, String) {
  io.println("To " + email + ": reset your password at " + link)
  Ok(Nil)
}

page(title: String, body: String) -> String {
  "<!doctype html><title>" + title + "</title><main>" + body + "</main>"
}

main() {
  let keys = ["a secret of at least thirty-two bytes"]
  let outcome = sqliter.with_connection(sqliter.Memory(), sqliter.defaults(), fn(db) {
    let _ = sqliter.execute_script(db, accounts.migration())
    let users =
      accounts.setup(db, keys)
      .with_mailer(fn(email, link) { send_reset_email(email, link) })
      .with_layout(fn(title, body) { page(title, body) })
    Ok(users.routes() != [])
  })
  assert outcome == Ok(True)
}
```

Passwords are hashed with [Keystone](https://hex.pm/packages/keystone):
PBKDF2-SHA256 with 600,000 rounds. Older hashes are made again when their
owner signs in. Reset links are signed tokens that expire after an hour
and stop working once the password changes. Ten failed sign-ins in 15
minutes pause that address (and that client, behind a trusted proxy).
Reset requests answer the same whether or not the address has an account.
Without `with_mailer`, reset links print to the server log, which suits
development. Set `SITE_URL` in production so links name the real site.
Use `closed()` when accounts are made another way.

## The signing key

Every app has a `SECRET_KEY_BASE`. It signs sessions, CSRF-protected forms
and admin sign-ins.

- **Development:** `hotspur new` writes a fresh key to the project's `.env`,
  which Git ignores.
- **Production:** the app refuses to start without a key. Set it in the
  server's environment.
- **A new key:** `hotspur secret` prints 64 random bytes as hex.
- **Rotating:** to replace a key, set the new one as `SECRET_KEY_BASE` and
  the old one in `SECRET_KEY_BASE_PREVIOUS`. Sign-ins keep working and are
  signed again with the new key.
- **No key in development:** an older checkout that has none gets a key for
  that run, with a warning, so sign-ins end when the server restarts.

Code reads the keys with `config.secret_keys()`.
