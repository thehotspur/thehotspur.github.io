---
layout = "guide"
title = "Getting started"
order = 1
slug = "getting-started"
description = "Make a new app, run it, and add the first resource."
---

<!-- SPDX-License-Identifier: Apache-2.0 -->

Make a new app, run it, and add the first resource. Each guide after this one builds on what this one sets up.

## Install the CLI

Hotspur needs Erlang/OTP 29 and [Pooka](https://pooka.run). Install the
`hotspur` command on macOS or Linux:

```sh
curl -fsSL https://raw.githubusercontent.com/thehotspur/hotspur/main/install.sh | sh
```

It checks the download against the release's SHA-256 checksum and puts
`hotspur` in `~/.local/bin`. `hotspur version` prints the version and says
when a newer release is out; run the script again to update.

## Generate a project

```sh
hotspur new bookstore
hotspur new catalogue --api
```

Each project depends on Hotspur from Hex, in the range that matches the
command-line tool you installed: `hotspur = ">= 0.1.0 and < 0.2.0"`.

Working on Hotspur itself? Run `pooka export escript` in a checkout and use
`build/hotspur` from there: new projects then depend on that checkout by
path. Set `HOTSPUR_PATH` to point a copied escript at a checkout.

## Serve and scaffold an HTML app

From the directory where you generated `bookstore`, use the same CLI:

```sh
cd bookstore
hotspur serve --port 4000
```

Open `http://127.0.0.1:4000/` for Hotspur's welcome page. In another terminal,
from the generated app directory:

```sh
hotspur generate scaffold Note title:string body:text due_on:date:optional done:bool
hotspur db migrate
pooka test
```

Restart the server to load the generated routes. Open
`http://127.0.0.1:4000/notes` to list records. Use **New Note** to create a
record, open its title to see it, and use **Edit** or **Delete** on the
record page. Form writes use POST and redirect after saving. A form with
blank required fields or values of the wrong type comes back with a message
beside each field. The generated test exercises CRUD in an isolated SQLite
database, using the generated migration.

Edit the generated Tuck files in `src/bookstore/views/notes/` and the
stylesheet in `assets/css/notes.css`. Changes are picked up on the next
request.

## Reloading while you work

`hotspur serve` watches Pooka source, Erlang FFI, `pooka.toml`,
`pooka.lock` and the development configuration. It builds each change
before restarting, so the previous app keeps serving while it compiles.

- **Invalid configuration or a failed build:** the previous app keeps
  serving and the error is shown in the terminal.
- **A crash at startup:** if the rebuilt app fails to start, `serve` keeps
  watching and the next saved change builds and starts it again.
- **Dependencies:** a change to `pooka.toml` downloads the new packages and
  updates `pooka.lock` as part of the rebuild.
- **Ctrl+C:** stops `serve` and the app together, and the port is free for
  the next start.

Open pages refresh themselves through a development-only event stream at
`/__hotspur/reload`:

- after a code change, once the new app is up;
- right away after a view edit, since views are read on every request;
- for a stylesheet edit, by swapping just that stylesheet in place.

A failed build leaves the page as it is. The script is added only to HTML
responses under `hotspur serve`, never in production.

 The API starter serves a minimal JSON response at `GET /`. The HTML
starter includes a home controller and Tuck view you can activate in
`routes.pooka`. Scaffold the first model when your app needs it.

Run `hotspur db seed` to load development seed data explicitly. Use
`hotspur db rollback` to reverse the latest migration or
`hotspur db rollback --step 2` to reverse the latest two.

Run `pooka test` here to check the generator and exercise routes over a
real socket. See Hotspur decisions for
the planned CLI and framework API.

## Application conventions

Edit `src/<app>/application.pooka` to attach middleware and supervised
workers. The entry point calls `app.run(application.configure)`. Return
`app.Ready(application)` for a ready-to-start app, or `app.SQLite(fn(db) { ... })`
when Hotspur should open the configured database first. Keep routes in `routes.pooka`. Files under `assets/` are available
under the same path in the URL, such as `/assets/css/app.css`.

```pooka
module main

import hotspur as server
import hotspur/app
import pooka/http

// A middleware that adds a header to every response.
class Powered with server.Middleware {
  call(request: http.Request, next: fn(http.Request) -> http.Response) -> http.Response {
    next(request).with_header("x-powered-by", "Hotspur")
  }
}

routes() -> List(server.Route) {
  [server.get("/", fn(_request) { http.text(200, "Home") })]
}

configure(environment: server.Environment) -> app.Configuration {
  app.Ready(server.Application(routes(), [Powered()], [], environment, True))
}

main() {
  let assert app.Ready(application) = configure(server.Environment.Test)
  let response = server.handler(application)(http.default_request())
  assert response.header("x-powered-by") == Some("Hotspur")
}
```
