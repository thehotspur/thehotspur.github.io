---
layout = "guide"
title = "Deploying"
order = 14
slug = "deploying"
description = "hotspur build compiles the app with production settings and stages everything it needs to run."
---

<!-- SPDX-License-Identifier: Apache-2.0 -->

`hotspur build` compiles the app with production settings and stages
everything it needs to run in `build/prod`:

- `build/prod/erlang`: the compiled app and its dependencies, each with its
  `priv` folder;
- `build/prod/site`: `config/production.toml`, the views, `assets` and
  `priv` folders, and a `start` script.

Copy `build/prod` to the server, set its environment, and run
`build/prod/site/start`. It sets `HOTSPUR_ENV=production` and starts the app
with `erl`, so the server needs Erlang/OTP but not Pooka.

## Before the first start

- Set `SECRET_KEY_BASE`; production refuses to start without it. Make one
  with `hotspur secret`.
- Set the database: `[database]` in `config/production.toml`, or
  `DATABASE_URL`.
- Apply migrations with `hotspur db migrate --env production`.
- Behind a proxy that ends TLS, set `[server] trust_proxy = true` (see the
  security guide).

## Health and restarts

Run the app under a service manager such as systemd, which restarts it if
it stops. Logs go to standard output.

Every app answers `GET /up` with `200 ok`, so a load balancer, container
health check or uptime monitor has something to ask. To check more, such as
the database, declare your own `/up` route; it answers instead.
