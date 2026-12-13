---
layout = "guide"
title = "Spurs"
order = 16
slug = "spurs"
description = "Spurs add ready-made parts to an app."
---

<!-- SPDX-License-Identifier: Apache-2.0 -->

Spurs add ready-made parts to an app: `backstage` (the development
dashboard and mail preview), `blueprint` (the API explorer), `backoffice` (an
admin panel), `lively` (live views) and `blackbox`. List the ones an app
uses in a `[spurs]` section of `pooka.toml`:

```toml
[spurs]
backoffice = "0.1.0"
lively = { path = "../lively" }
```

A version names a release in the spur catalogue; a `path` or a `git`
table points at a spur directly. Pooka ignores `[spurs]`, so Hotspur keeps
a matching block in `[dependencies]`, between two comment lines. Install a
spur with `hotspur install backstage`, which adds it, copies its templates
and mounts it in `application.pooka`. `hotspur add spur NAME` only adds it,
and you can also edit `[spurs]` and run `hotspur spurs sync`.
`hotspur serve`, `build`, `setup` and `routes` sync it too.

Write a spur of your own with `hotspur new spur NAME`. A spur is a Pooka
package with a `spur.toml` beside its `pooka.toml`: its name, the Hotspur
versions it supports, whether it is for `development` or `runtime`, and a
`usage` example. Files under `templates/` are copied into the app when it
adds the spur. `hotspur publish spur` checks the spur, and once its
version's tag is pushed, opens a pull request that lists it in the
catalogue.
