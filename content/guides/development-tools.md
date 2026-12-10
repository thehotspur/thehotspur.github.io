---
layout = "guide"
title = "Development tools"
order = 15
slug = "development-tools"
description = "In development, Hotspur explains failures in the browser, logs each request, and offers pages that show what the app is doing."
---

<!-- SPDX-License-Identifier: Apache-2.0 -->

In development, Hotspur explains failures in the browser, logs each request, and offers pages that show what the app is doing.

## Development error pages

Hotspur includes a generated request ID in `X-Request-ID`. Development error
pages show source context when available, and documented API actions link to
their entry in the OpenAPI request monitor. The inspector shows the response
type, byte count, and a bounded timeline. The history stores up to 50
documented requests and omits request and response contents. Production serves
generic error responses and leaves the development tools unmounted.

To add **Open in VS Code** links alongside **Copy path**, opt in from
`config/development.toml`.

```toml
[diagnostics]
editor = "vscode"
```

Links open existing workspace files at their reported line and column.
The browser handles the editor URL.

## Development diagnostics

In development, a failed request shows a page with what went wrong, the
request with its query and headers, and the controller action. Cookies and
authorization headers are filtered even there.

- A missing view shows the path Hotspur tried.
- A Tuck syntax or render error shows the template's line and column with an
  excerpt, and Tuck's hint when a name is misspelled.
- A controller `panic`, failed `let assert` or other crash shows the line
  in your source where it happened, with an excerpt and the stack.

Requests under `/api/`, requests that ask for JSON, and apps marked
`as_api()` get the same details as JSON instead. Each failure is logged once
through Loggit with the method, path and action.

In production, HTML requests get the static 500 page and JSON requests get
`{"error":"Internal server error"}`, with no paths, source, headers or
submitted values. Error responses are marked `no-store`. Normal 404, 422 and
`view.error_page` responses are unchanged. The
Mishaps example fails in every one of these
ways.

## Logging and telemetry

`hotspur serve` keeps the console focused on Hotspur's own logs and build errors. Hotspur uses Loggit to
announce the listening port once Whiplash and application workers are ready.
Development requests handled by Hotspur produce one completion line with the
HTTP method, path, status and elapsed time. Query strings, headers and bodies
stay out of the log. A failed render or a crashed controller adds one error
line with the method, path and action, and the request still completes with
a 500 (see [development diagnostics](#development-diagnostics)).
To collect request timing, add `hotspur/telemetry.Requests(bus)` to the
application's middleware with a Tattle bus you configure. Hotspur emits
`http.request` span events (start, stop and exception), with the HTTP method as metadata.

## App watcher and runtime

`/dev/watcher` shows what `hotspur serve` is doing: which files changed,
each build, and whether the app restarted. A build that fails shows the
compiler's output on the page while the last good build keeps serving. View
and stylesheet edits, which reload without a restart, appear in the same
timeline. Serve keeps the last 50 events in `build/hotspur-watcher.json`.

`/dev/runtime` refreshes every two seconds while its tab is visible. It
shows uptime, the memory breakdown, process, port, atom and ETS use against
their limits, reductions, garbage collections and I/O per second, the
processes using the most memory and doing the most work, any process with
waiting messages, and the loaded applications. It shows process names and
current functions, never their state or messages.

## Error tracker

Open `/dev/errors` in an app that mounts the development tools. The tracker
groups recent failures by route, HTTP status, and diagnostic category. Open a
group to switch between its recent occurrences and inspect their timelines.
The request and error pages update over server-sent events.

Production error capture is opt-in, and [Mishap](https://hex.pm/packages/mishap)
keeps the records. Before starting the application, create the storage
tables with `mishap.initialize(store)`, where `store` is a `mishap.Store`
pointing to an application-owned SQLite file. Install
`blackbox.Capture(store)` early in the middleware list to record final
5xx responses.

Failures outside requests can be recorded too. Pass
`mishap.from_loggit(store)` to `loggit.subscribe(Level.Error, 64, …)`.
Error events are grouped by their top stack frame, or by an `error_group`
field the app sets. Events that carry a `request_id` are left to `Capture`.
Attach `mishap.from_tattle(store)` to a Tattle bus to record spans that
end in an exception, grouped by event name.

`blackbox.dashboard(path, store, permits)` shows the groups in production
to signed-in people that `permits` accepts. It receives the user ID from
`auth.user()`, and strangers are sent to sign in. Each group lists its 50
most recent occurrences with their request IDs, and can be marked resolved.
A resolved group that happens again opens again, marked as a regression.
Read the data directly with `mishap.groups_where`, `mishap.find` and `mishap.occurrences`, and use
`mishap.prune_before(store, cutoff_ms)` for retention.

The store keeps aggregate counts, route templates or code locations,
categories, timestamps and request IDs. It omits raw paths, payloads, log
messages and exception messages.

## Admin panel

An optional panel for listing, searching, creating, editing, deleting,
importing and exporting records. It stays off until `ADMIN_PASSWORD` (12
characters or more) is set in the environment or `.env`.

**Install.** In an app, run:

```sh
hotspur admin install
```

This does three things:

- writes `src/<app>/admin_panel.pooka`, with every table of the
  development database registered;
- adds `ADMIN_USER` and a generated `ADMIN_PASSWORD` to `.env`, and prints
  them once;
- mounts the panel at `/admin` in `application.pooka`, when that file still
  has the starter's shape. Otherwise it prints the line to add.

Register more tables with `hotspur admin resource TABLE`. By hand, mounting
is one call:

```pooka
module main

import hotspur as server
import pooka/http
import backoffice
import backoffice/sqlite
import sqliter

main() {
  let outcome = sqliter.with_connection(sqliter.Memory(), sqliter.defaults(), fn(db) {
    let _ = sqliter.execute_script(
      db,
      "CREATE TABLE books (id INTEGER PRIMARY KEY, title TEXT NOT NULL, status TEXT NOT NULL);"
    )
    let routes = [server.get("/", fn(_request) { http.text(200, "Shop") })]
    let application = server.Application(routes, [], [], server.Environment.Development, True)
    let mounted = backoffice.mount(application, backoffice.Admin("/admin", "Shop admin", [
      sqlite.table(db, "books").configure("status", fn(field) {
        field.one_of(["draft", "published"])
      }),
    ]))
    Ok(mounted.routes != [])
  })
  assert outcome == Ok(True)
}
```

**Resources.** `admin/sqlite` turns a SQLite table into a resource:

- **Fields:** kinds come from column types and names. `NOT NULL` columns
  without a default are required. The primary key and timestamps are
  read-only.
- **Queries:** search covers the text columns, sorting is limited to known
  fields, and all SQL is parameterised.
- **Other stores:** they can implement `backoffice.Resource` directly: fields,
  plus page, find, create, update and delete.
- **Adjusting fields:** use `configure(name, fn(field) { ... })` with
  `labelled`, `mandatory`, `optional`, `unlisted`, `read_only`, `as_kind`,
  `one_of` and `sensitive`. Drop a field with `without(name)`.

**Permissions.** A resource offers every action unless limited with
`only([backoffice.Action.View, backoffice.Action.Export])`.
`Admin(...).with_policy(fn(user, slug, action) { ... })` decides per user on
top of that. Both are checked on every request: a refused action answers
403, and the pages hide what isn't allowed.

**Sensitive fields.** Columns named like `password`, `password_hash`,
`token`, `secret`, `api_key`, `…_token` or `…_hash` are sensitive
automatically; any field can be made so with `sensitive()`. Their values
are never:

- listed or shown on a record's page;
- searched;
- exported.

Their edit inputs start empty, and leaving one empty keeps the stored
value.

**CSV import.** An upload route. Commas, semicolons or tabs. Columns match
field names or labels, and an `id` column updates existing records. Every
row is checked before anything is written; "Check only" reports what would
change.

**CSV export.** All records, without sensitive fields. Cells that a
spreadsheet would run as formulas are neutralised.

**Sign-in.** One account for now: `ADMIN_USER`, `admin` by default. The
password is compared in constant time, and a failure is answered slowly.

The panel keeps its own server-side sessions, apart from the app's:

- signing in gives a new session ID, and signing out deletes it;
- an hour without a request, or eight hours in all, ends a session;
- changing the password ends every earlier sign-in.

Production uses a `__Host-`, HTTPS-only cookie.

**Audit.** Every write, import and export is logged with the user.
