---
layout = "guide"
title = "Routing"
order = 2
slug = "routing"
description = "Routes connect a method and a path to the action that answers it."
---

<!-- SPDX-License-Identifier: Apache-2.0 -->

Routes connect a method and a path to the action that answers it. They are tried in the order they are listed, and the first that fits answers.

## Resource routes

Register only the actions the controller offers:

```pooka
module main

import hotspur as app
import pooka/http

index(_request: http.Request) -> http.Response {
  http.text(200, "All books")
}

show(_request: http.Request, params: app.Params) -> http.Response {
  let assert Some(isbn) = params.get("isbn")
  http.text(200, "Book " + isbn)
}

main() {
  let routes = app.resource("/books", "isbn", "Books", [app.index(index), app.show(show)])
  let handle = app.handler(app.Application(routes, [], [], app.Environment.Test, False))
  let assert Ok(request) = http.get("http://127.0.0.1/books/978-0")
  assert handle(request).text() == Ok("Book 978-0")
}
```

Add `app.update` and `app.destroy` for PATCH and DELETE endpoints. For HTML
forms use `app.update_form` and `app.destroy_form`. Add custom GET actions with `app.collection_get` or `app.member_get`,
or register individual routes with `app.get` and `app.post`. Use
`app.url_for(routes, "Books.show", app.Params([#("isbn", isbn)]))` to
build an encoded path from the registered route.

## Companion packages

Run `hotspur install PACKAGE` from the generated app. Use
`hotspur install PACKAGE@VERSION` to choose a version, or pass `--dev` for
a package used only by tests or development tooling. Commit the updated
`pooka.toml` and `pooka.lock` with the app.

Register what the package exposes in `application.pooka`. Add its route
list to your routes, and put middleware in the order you want requests
to enter it. If a package needs a background process, pass its
`supervisor.Child` in the third argument of `server.Application`; Hotspur
starts it under the application supervisor and stops it when the listener
shuts down. Keep the application’s existing workers in that list.

Use the `environment` passed to `configure` for environment-specific
registration. Read settings through `config.current()` and secrets
through `config.env("NAME")`. When a plugin needs a database connection,
register it inside the `app.SQLite` callback. For a test, start your
configured application on port `0`, exercise the route via the returned
port, and stop the listener. See the [route and worker tests](https://github.com/thehotspur/hotspur/blob/main/test/routes.spec.pooka)
for a working example.
