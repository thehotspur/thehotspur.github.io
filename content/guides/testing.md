---
layout = "guide"
title = "Testing"
order = 11
slug = "testing"
description = "Hotspur apps test with pooka test, one module per file in test/."
---

<!-- SPDX-License-Identifier: Apache-2.0 -->

Hotspur apps test with `pooka test`. Tests live in `test/`, one module per
file ending in `.spec.pooka`, and a generated app and every scaffold come
with tests that pass.

## Testing actions without a server

`app.handler(application)` turns an application into a function from a
request to a response, with the same routing, middleware, limits and error
handling as the running server. Most tests need nothing more:

```pooka
module main

import hotspur as app
import pooka/http

main() {
  let routes = [app.get("/", fn(_request) { http.text(200, "Hello") })]
  let handle = app.handler(app.Application(routes, [], [], app.Environment.Test, False))
  assert handle(http.default_request()).text() == Ok("Hello")
}
```

Build requests with `http.get(url)` and `http.post(url)`, and add headers,
cookies and bodies with `with_header` and `with_body`. To test a signed-in
page, take the `set-cookie` header from the response that signed in and
send it back as `cookie`.

## Testing with a database

Scaffolded tests open an isolated SQLite database, apply the app's
migrations to it, and run the action against it, so they never touch the
development database. Use `sqliter.Memory()` for a database that lives only
for the test.

## Testing over a socket

For streams, WebSockets and anything that depends on the connection, start
the app on port 0 with `app.start(whiplash.options(0), routes, environment)`,
talk to it with `pooka/httpc` at the port the result carries, and stop it
with `whiplash.stop`.

## Tests run together

Tests in one run share a node and run at the same time. Give each test its
own files, tables and ports, and do not rely on state another test leaves.
