---
title = "Command line"
order = 2
slug = "command-line"
description = "Every command of the hotspur tool."
---

<!-- SPDX-License-Identifier: Apache-2.0 -->

Run `hotspur --help` for the list, or `hotspur COMMAND --help` for one
command. Run the commands from the app's directory, except `new`.

## Projects

| Command | What it does |
| --- | --- |
| `hotspur new NAME` | Create an HTML app in a new directory |
| `hotspur new NAME --api` | Create a JSON API app |
| `hotspur setup` | Download dependencies and create or migrate the development database |
| `hotspur install NAME[@VERSION]` | Add a spur and mount it, or add a Hex package with `pooka add` |
| `hotspur version` | Print the version and say if a newer release is out |
| `hotspur --version` | Print only the version |

## Serving and building

| Command | What it does |
| --- | --- |
| `hotspur serve [-p PORT]` | Run the app, rebuild it when its code changes, and reload the browser. The default port is 4000 |
| `hotspur routes` | List the app's routes |
| `hotspur build` | Build with production settings and stage the release in `build/prod/site` |
| `hotspur openapi export [-o FILE]` | Write the OpenAPI document of the documented routes, to `openapi.json` by default |
| `hotspur errors` | Write missing default error pages to `priv/static` and refresh the ones you have not changed |
| `hotspur secret` | Print a new `SECRET_KEY_BASE`: 64 random bytes as hex |

A build that fails while `serve` runs keeps the last good build serving;
fix the file and save to try again.

## Generators

| Command | What it does |
| --- | --- |
| `hotspur generate scaffold NAME FIELD:TYPE ...` | Add a resource: migration, model, controller, views and tests |
| `hotspur generate model NAME KEY:TYPE [FIELD:TYPE ...]` | Add a Norman model and its codec |
| `hotspur generate controller NAME` | Add a controller and its test |
| `hotspur auth install` | Add accounts: sign up, sign in, sign out and password reset |
| `hotspur admin install` | Add the admin panel at `/admin`, from the `backoffice` spur |
| `hotspur admin resource TABLE` | Register one more table in the admin panel |

Field types are `string`, `text`, `int`, `float`, `bool` and `date`; add
`:optional` to allow a missing value, and use `field:references:table.key`
in models. A scaffold that would change a file you edited is a conflict:
in a terminal you are asked about each one, `--skip` keeps your files,
`--force` replaces them, and `--pretend` shows the plan without writing.

## The database

| Command | What it does |
| --- | --- |
| `hotspur db status` | List which migrations have run |
| `hotspur db migrate` | Apply the pending migrations |
| `hotspur db rollback [--step N]` | Reverse the last migration, or the last `N` |
| `hotspur db seed` | Load development data; never runs in production |

`--env production` uses `config/production.toml` instead of the
development settings, and `HOTSPUR_DATABASE` replaces the configured
database path.

## Spurs

| Command | What it does |
| --- | --- |
| `hotspur install NAME[@VERSION]` | Add a spur from the catalogue and mount it in `application.pooka` |
| `hotspur add spur NAME[@VERSION]` | Add a spur without mounting it |
| `hotspur install NAME --path DIR` | Add and mount a spur from a local directory |
| `hotspur spurs sync` | Bring `[dependencies]` in line with `[spurs]` |
| `hotspur new spur NAME` | Create a spur with a passing test |
| `hotspur publish spur [--dry-run]` | List this spur's version in the catalogue |
| `hotspur spurs check CATALOGUE` | Check a catalogue file |

`setup`, `routes`, `build` and `serve` sync spurs before they start. See
[spurs](/docs/spurs/) for the formats.
