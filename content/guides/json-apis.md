---
layout = "guide"
title = "JSON APIs"
order = 7
slug = "json-apis"
description = "An API app answers JSON, checks request bodies against the schemas in its route contracts, and describes itself in OpenAPI."
---

<!-- SPDX-License-Identifier: Apache-2.0 -->

An API app answers JSON, checks request bodies against the schemas in its route contracts, and describes itself in OpenAPI.

## JSON errors and validation

Every JSON error is a problem details object (RFC 9457), sent as
`application/problem+json`:

```json
{"type":"about:blank","title":"Unprocessable Content","status":422,
 "detail":"The request body is not valid.",
 "errors":[{"pointer":"#/title","detail":"must be at least 1 character long"}]}
```

Hotspur uses this shape in several places:

- API scaffolds;
- the error boundary, which adds `kind`, `request`, `action`, `source` and
  `trace` in development and only the status in production;
- unknown paths for JSON requests;
- database failures.

Send your own with [Hiccup](https://hex.pm/packages/hiccup):
`hiccup.respond(404, "No book has the id 7.")` or
`hiccup.invalid([hiccup.FieldError("#/title", "is required")])`.

A contract's request schema checks the body before the action runs:
`documented(app.Contract(summary, response, Some(input)))` answers 415 for a
body that is not JSON, 400 for malformed JSON and 422 listing every invalid
field. Call `schema.body(request, input)` to check a body by hand. The
checker supports `type`, `required`, `properties`,
`additionalProperties: false`, `items`, `minItems`, `maxItems`,
`minLength`, `maxLength`, `minimum`, `maximum` and `enum`; other keywords
are ignored.

In the OpenAPI document, each operation's `operationId` is its route name,
or its method and path when it has none. Each operation also lists the
problem responses it can return: 400, 415 and 422 with a body, 404 with
path parameters, and always 500. They all refer to one shared
`components/schemas/Problem`.

## API docs

`blueprint.mount` serves Hotspur's API docs for the documented routes at a
path you choose. API starters mount them at `/docs` in `application.pooka`:

```pooka
module main

import hotspur as app
import pooka/http
import pooka/list
import blueprint

main() {
  let routes = [app.get("/books", fn(_request) { http.json(200, "[]") })]
  let routes = blueprint.mount("/docs", "Catalogue API", routes, app.Environment.Development)
  assert list.length(routes) > 1
}
```

Open `http://127.0.0.1:4000/docs` while `hotspur serve` runs. The page lists
each operation with its parameters, request body and responses, read from
`/docs/openapi.json`. Each operation has a **Try it** form that sends a real
request to the app and shows the answer; a JSON body starts from the
schema. A filter narrows the list, and each operation has its own link,
such as `/docs#get-api-books-id`.

Below the operations, the last 50 calls to documented routes are listed
with their method, route, status and time, from this page or anywhere else.
Only those four values are kept, in memory, and they are cleared on restart.

In test and production `mount` returns the routes unchanged, so the docs
path answers 404. A base path must start with `/`, must not end with one,
and may use only letters, digits, `-`, `_` and `/`; otherwise nothing is
mounted. The page is Hotspur's own HTML, CSS and script in
`priv/blueprint`, with nothing loaded from elsewhere. The
Catalogue example is an API with docs.

For operations protected by bearer authorization, add `.requiring_bearer()`
to the route contract. OpenAPI includes the bearer scheme and a 401 response,
and the explorer offers a masked token field. The application still enforces
the credential through its middleware or route handler.

`hotspur build` reads `config/production.toml`, compiles production BEAM
files, and stages views and assets under `build/prod/site`. Run
`build/prod/site/start` from the build machine, or deploy both the
`site` and `erlang` directories together on the same supported target.
The build copies each package's `priv` directory beside its `ebin`, so
runtime resources such as Sqliter's native library are included. At run
time the app reads `config/production.toml`, and relative database paths
are relative to `build/prod/site`. Set `HOTSPUR_DATABASE` to keep the
database elsewhere; it replaces the configured path for the server and for
database tasks.

On the server, `build/prod/site/start migrate` applies pending migrations
and `build/prod/site/start status` lists them, without starting the app.
From the project, `hotspur db migrate --env production` does the same with
`config/production.toml`. `db status` and `db rollback` take `--env` too, and
`db seed` never runs in production.

Each migration runs in its own transaction together with its history
record. A failing migration names its file and SQLite's error, keeps the
migrations before it, and leaves nothing of itself. Two `migrate` commands
at once apply each migration once. A rollback reads every down file first
and reverses in one transaction, so a missing or failing down file
reverses nothing.

CLI status messages and Loggit levels use colour in a terminal.
Set `NO_COLOR=1` for plain output.

## Inspect and build

`hotspur routes` lists the registered routes. While `hotspur serve` is running,
it reads the table from the live development app without starting Pooka.
If the server is stopped, it starts the app in inspection mode. For JSON APIs, attach a
contract with `route.documented(...)`, then run
`hotspur openapi export --output openapi.json`. Schemas are explicit. A
contract documents a 200 response unless you change it with
`.responding(201)` or `.responding(204)`. API scaffolds attach contracts
built from their fields with `contract(...)` in the generated controller.
