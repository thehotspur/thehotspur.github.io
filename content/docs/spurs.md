---
title = "Spurs"
order = 3
slug = "spurs"
description = "The formats behind spurs: the [spurs] section, spur.toml, and catalogue entries."
---

<!-- SPDX-License-Identifier: Apache-2.0 -->

A spur is a Pooka package made for Hotspur apps. The
[spurs page](/spurs/) lists the ones in the catalogue.

## In an app

An app lists its spurs in a `[spurs]` section of `pooka.toml`:

```toml
[spurs]
backoffice = "0.1.0"
lively = { git = "https://github.com/ada/lively", tag = "v2.0.0" }
local_tools = { path = "../local_tools" }
```

A version names a release in the catalogue. A `git` table with a `tag`, or a
`path` table, points at a spur directly. Pooka ignores `[spurs]`, so Hotspur
keeps a matching block in `[dependencies]`, between two comment lines that
say not to edit it. `hotspur spurs sync` rewrites the block; `setup`,
`routes`, `build` and `serve` run it first.

## spur.toml

Beside its `pooka.toml`, a spur has a `spur.toml`:

```toml
name = "backoffice"
hotspur = ">= 0.1.0 and < 0.2.0"
kind = "runtime"
usage = """
backoffice.mount(application, backoffice.Admin("/admin", "My admin", [sqlite.table(db, "books")]))
"""
```

| Field | Meaning |
| --- | --- |
| `name` | The spur's name, the same as its package |
| `hotspur` | The Hotspur versions it works with |
| `kind` | `development` for tools used while working on an app, `runtime` for parts that run in production |
| `usage` | The code `hotspur add spur` shows after adding it |

Files under `templates/` are copied into the app when it adds the spur;
files already there are left alone. `hotspur new spur NAME` creates this
layout with a README, a CHANGELOG and a passing test.

## The catalogue

The [catalogue](https://github.com/thehotspur/catalogue) is a
`catalogue.json` with one entry per spur:

```json
{
  "name": "backoffice",
  "repository": "https://github.com/thehotspur/backoffice",
  "description": "An admin panel for Hotspur apps",
  "kind": "runtime",
  "hotspur": ">= 0.1.0 and < 0.2.0",
  "versions": ["0.1.0"]
}
```

A version `X` must be a tag `vX` in the spur's repository. Spurs are not on
Hex: an app depends on the tag.

## Listing a spur

1. Push the spur to a public GitHub repository.
2. Tag the version, `git tag v0.1.0 && git push origin v0.1.0`.
3. Run `hotspur publish spur --dry-run` to see the entry, then
   `hotspur publish spur` to open a pull request to the catalogue.

`publish spur` runs the spur's tests and checks that the tag is pushed
before it opens the pull request.
