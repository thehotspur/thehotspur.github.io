---
layout = "guide"
title = "Live updates"
order = 10
slug = "live-updates"
description = "Pages can change while they are open: messages on channels, server-rendered region updates, and live views that keep their state on the server."
---

<!-- SPDX-License-Identifier: Apache-2.0 -->

Pages can change while they are open: messages on channels, server-rendered region updates, and live views that keep their state on the server.

## Channels

`hotspur/channel` publishes messages on topics:

```pooka
module main

import hotspur/channel

main() {
  let _route = channel.events("/updates", fn(_request) { Ok(["reports"]) })
  channel.subscribe("reports")
  // Elsewhere, after a report changes:
  assert channel.publish("reports", "changed", "17") == 1
}
```

Two routes subscribe a browser to them:

- `channel.events(path, topics)` streams server-sent events.
- `channel.socket(path, Socket(join, receive))` opens a WebSocket. Published
  messages arrive as JSON, and `receive` answers what the browser sends.

`topics` and `join` decide who may listen. These routes run before
middleware, so check the session or token in the route's authorization
callback. Apply the same rule to the `mount` callback of a live view.
Hotspur checks browser origin metadata before calling those functions.
Same-site requests from a different origin, such as a sibling subdomain,
are refused. Clients that omit browser metadata still go through application
authorization.

A denied SSE request keeps the callback's status, body and headers, including
`WWW-Authenticate`, and is marked `Cache-Control: no-store`. Whiplash answers a
refused WebSocket upgrade with 426. A subscriber that falls 1,000 messages
behind is closed and reconnects.

## Region updates

`hotspur/regions` changes parts of ordinary pages from the server, without
a live view process. An operation names a `data-hotspur-region`:

| Operation | Effect |
| --- | --- |
| `replace(name, html)` | the region becomes `html` |
| `update(name, html)` | the region's content becomes `html` |
| `append(name, html)` | `html` goes at the end |
| `prepend(name, html)` | `html` goes at the start |
| `remove(name)` | the region goes |

An appended element whose `id` is already in the region replaces it, so an
item sent twice shows once.

- **Broadcasting:** `regions.broadcast(topic, ops)` sends operations to
  every page that listens. A page listens with an element carrying
  `data-hotspur-stream="/path"`. `regions.stream(path, topics)` serves that
  path, over server-sent events.
- **As a form's answer:** `regions.respond(ops)` answers with operations
  instead of a page. Send it only when `navigation.requested(request)`;
  otherwise redirect as usual, so the form works without JavaScript.

Mishaps shows both at `/feed`.

## Live views

`lively` keeps a page's state in a server process while the page is
open. A view has four functions:

- **mount:** state from the request;
- **render:** HTML from the state;
- **decode:** browser events into typed events;
- **update:** applies a typed event to the state.

```pooka
module main

import pooka/http
import lively

class Refresh {}

layout(html: String) -> String {
  "<!doctype html><main>" + html + "</main>"
}

main() {
  let board = lively.view(
    fn(_request) { Ok(["Write the guide"]) },
    fn(tasks) { "<ul><li>" + list_join(tasks) + "</li></ul>" },
    fn(_name, _values) { Ok(Refresh()) },
    fn(tasks, _event) { tasks }
  )
  let routes = lively.routes("/board", board, fn(_request, html) { http.html(200, layout(html)) })
  assert routes != []
}

list_join(items: List(String)) -> String {
  match items {
    [] -> ""
    [first] -> first
    [first, ..rest] -> first + "</li><li>" + list_join(rest)
  }
}
```

The page is ordinary HTML first. Hotspur's script then opens a socket at
`/board/live`, and the view pushes fresh HTML after every change. In the
view's HTML:

- `data-live-click="name"` sends an event on click, with
  `data-live-value-*` attributes as its values;
- `<form data-live-submit="name">` sends the form's fields when submitted;
- `<form data-live-change="name">` sends them as they change.

Decoding refuses unknown or malformed events, so they never change state.
Several waiting messages are applied before a single render. The element
being typed in keeps its focus and text.

`view.following(topics, info)` subscribes the view to channel topics. When
the connection drops, the page reconnects with backoff and mounts again
from current data. Mishaps has a live board at `/board`.

A page can stay open longer than its session lasts. With
`view.guarded_by(sessions.keep_alive)`, the view checks the session before
each browser event and at each quiet ping. While the session is good,
socket activity counts as use, so it does not idle out. Once it has
expired or ended, the browser reloads the page, so the usual routes decide
what comes next (such as a sign-in page), and nothing is done for the old
session. Pages that visitors may use without a session pass the check.
