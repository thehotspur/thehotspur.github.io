---
layout = "guide"
title = "Controllers and views"
order = 3
slug = "views"
description = "Actions answer with responses, and most HTML responses come from Tuck templates with layouts and partials."
---

<!-- SPDX-License-Identifier: Apache-2.0 -->

Actions answer with responses. Most HTML responses come from Tuck templates, in layouts and partials, and navigation between pages can be made faster without changing them.

## Controller views

Bind a controller's template directory with `view.Pages`. Its
`render("index", fields)` resolves `index.tuck.html`, and `notfound()`
returns the app’s static 404 page from `priv/static/404.html` when present.

## Views, layouts and partials

The templates in `src/<app>/views/` form one Tuck library. A page refers to
other templates by their path in that folder:

```html
{% extends "layouts/app.tuck.html" %}
{% block title %}{{ title }} · {{ super() }}{% endblock %}
{% block content %}
  {% include "partials/back.tuck.html" %}
  <h1>{{ title }}</h1>
{% endblock %}
```

- **Layout:** HTML starters include `views/layouts/app.tuck.html`, with
  `title`, `head` and `content` blocks. The home page and scaffolded pages
  extend it. A scaffold adds the layout to an app that has none, and leaves
  an existing one alone.
- **Partials:** keep shared pieces in `views/partials/` and use
  `{% include %}`. Add `with name=value` to pass values explicitly, or `only`
  to pass nothing else.
- **Shared data:** `app.ViewData(fn(request) { [...] })` is middleware that
  supplies values every template sees. Starters use it for `app_name`. A
  page's own fields win over shared ones with the same name.
- **Escaping:** `.tuck.html` files escape values for HTML.

An error in a layout or a partial points at that file. A partial that does
not parse breaks only the pages that use it. Views are read on every request
in development. Elsewhere each views folder is read once, so restart the app
to pick up template changes.

## Static error pages

Every HTML starter gets the same Hotspur defaults with inline CSS. They are
also the runtime fallback if the static files are absent. HTML starters include `priv/static/400.html`, `403.html`, `404.html`,
`422.html`, `500.html`, and `503.html`. Unmatched routes and record lookups
use the 404 page automatically. Call `view.error_page(status)` to return
another page with its HTTP status. Keep form-specific validation details in
the form response.

`hotspur errors` brings an app's default error pages up to date, adding any
it lacks, among 400–429 and 500–504. Pages you have edited are kept.

## Page navigation

Add Hotspur's script to a layout's `<head>`, or write
`navigation.script_tag()` there:

```html
<script src="/__hotspur/hotspur.js" defer></script>
```

Same-origin links and forms are then fetched in the background. The body
is swapped and the address and history update; it is one page load for the
whole session. Controllers don't change:

- **Failed form:** a form that fails validation answers 422. It is shown in
  place, with focus on the first invalid field.
- **Saved form:** a form that saves redirects (303) to the saved page.

A region replaces only part of a page. Mark it with
`data-hotspur-region="name"` and point links or forms at it with
`data-hotspur-target="name"`, on the element or on an ancestor. Add
`data-hotspur-history="advance"` to update the address too. The server may
answer with the whole page; the script takes the region from it.
`navigation.region(request)` tells a controller which region was asked for,
and HTML responses carry `vary: hotspur-region`.

Anything the script cannot apply becomes an ordinary visit:

- another origin;
- a response that is not HTML;
- a missing region;
- changed stylesheets or head scripts.

Server errors show their whole page. `data-hotspur="false"` opts an element
out. Every page still works with JavaScript off. After each swap,
`hotspur:load` fires on `document`. The admin panel uses the script, and its
list is a region.

## Behaviours

The same script runs small client-side actions declared in HTML:

```html
<div data-behaviour="toggle">
  <button data-action="toggle#flip">Details</button>
  <div data-toggle-target="panel" hidden>…</div>
</div>
```

`data-action` lists `event->behaviour#method`. The event may be left out:
a click, a form's submit, or a field's input. Behaviours connect and
disconnect as elements come and go, including after a page swap.

Hotspur ships six:

| Behaviour | What it does |
| --- | --- |
| `toggle` | shows and hides `panel` targets |
| `copy` | copies the `source` target |
| `count` | counts characters against `maxlength` |
| `confirm` | asks before a click or submit; `data-confirm-message` sets the question |
| `autosubmit` | submits a filter form as its fields change |
| `dismiss` | removes the element |

Define your own with `Hotspur.behaviour("name", class { connect() {} … })`.
Inside, `this.target(name)`, `this.targets(name)` and
`this.value(key, fallback)` read the element's targets and
`data-name-key` attributes.

## Feeds and sitemaps

[Feedbag](https://hex.pm/packages/feedbag) writes Atom and RSS feeds,
sitemaps and sitemap indexes. Serve them from ordinary routes:

```pooka
module main

import feedbag.{Feed}
import hotspur as app
import pooka/http

build_feed() -> Result(String, String) {
  let site = "https://notes.example"
  feedbag.atom(Feed(feedbag.link(site, "/feed.xml"), site, "Notes", "", "Ada", "2026-12-01", []))
}

main() {
  let feed = app.get("/feed.xml", fn(request) {
    feedbag.respond(request, "application/atom+xml; charset=utf-8", build_feed())
  })
  let handle = app.handler(app.Application([feed], [], [], app.Environment.Test, False))
  let assert Ok(request) = http.get("http://127.0.0.1/feed.xml")
  assert handle(request).header("etag") != None
}
```

where `build_feed()` returns `Result(String, String)`, made with
`feedbag.atom(feed)`.

- **Addresses:** every address must be absolute and canonical, and a
  relative one is refused rather than guessed. Build them from
  `[site] url` (or `SITE_URL`) with `feedbag.link(base, path)`.
- **Content:** include only what is public: published, not future-dated,
  not private.
- **Escaping and caching:** Feedbag escapes everything for XML and answers
  with an `ETag`, and with 304 when a reader already has the current
  version.

The Blog example serves `/feed.xml`, `/rss.xml` and `/sitemap.xml`.
