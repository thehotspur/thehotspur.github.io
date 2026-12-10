---
layout = "guide"
title = "Configuration"
order = 12
slug = "configuration"
description = "Settings live in config/<environment>.toml, can be overridden from the environment, and are read once at start-up."
---

<!-- SPDX-License-Identifier: Apache-2.0 -->

Settings live in `config/<environment>.toml`, can be overridden from the environment, and are read once at start-up.

## Configuration

Each environment has a file, `config/development.toml`,
`config/production.toml` or `config/test.toml`. The generated files list
every setting with a comment. A setting comes from the first of these that
has it:

1. the process environment;
2. `.env` in the project root, in development only;
3. the environment's TOML file;
4. Hotspur's default.

| Setting | TOML | Environment | Default |
| --- | --- | --- | --- |
| Listen port | `[server] port` | `PORT` | 4000 |
| Listen address | `[server] host` | `HOST` | `127.0.0.1` |
| Database kind | `[database] adapter` | from `DATABASE_URL` | `sqlite` |
| SQLite file | `[database] path` | `HOTSPUR_DATABASE` | |
| PostgreSQL or MySQL | `[database] url` | `DATABASE_URL` | |
| Connection pool | `[database] pool` | `DATABASE_POOL` | 5 |
| Signing key | | `SECRET_KEY_BASE` | required in production |
| Earlier signing keys | | `SECRET_KEY_BASE_PREVIOUS` | |
| Largest request body (bytes) | `[limits] max_body` | | 1048576 |
| Time to receive a request (ms) | `[limits] request_timeout` | | 30000 |
| Open connections | `[limits] max_connections` | | 1024 |
| Handlers running at once | `[limits] max_requests` | | 512 |
| Time for one handler (ms) | `[limits] handler_timeout` | | 30000 |
| Upload directory | `[uploads] directory` | | `tmp/uploads` |
| Largest upload (bytes) | `[uploads] max_bytes` | | 10485760 |
| Files, and parts, in one upload | `[uploads] max_files`, `max_parts` | | 8, 64 |
| Uploads arriving at once | `[uploads] max_concurrent` | | 16 |
| Disk for uploads in progress (bytes) | `[uploads] max_disk` | | 1073741824 |

New projects include `.env.example`. Copy it to `.env` for local settings
and secrets, such as a `DATABASE_URL` with a password. `.env` is ignored by
Git and never read in production: set real environment variables on the
server. A broken `.env` line is reported by its number, without printing
its value.

## Reading configuration in code

In application code, `config.current()` returns the running environment's
configuration. Its `database.connection` holds the host, port, user,
password and database name parsed from `DATABASE_URL`, ready to pass to a
PostgreSQL or MySQL client. The
PostgreSQL and
MySQL catalogues do this.
`config.env("NAME")` reads any other variable, such as an API key, from the
environment or `.env`.

## Request limits

The listener refuses what it can before the app sees a request:

- **Oversized bodies:** a body over `max_body` gets 413. With a declared
  length it is refused before the body is read; a chunked body is refused
  as soon as it passes the limit.
- **Slow clients:** a request not received within `request_timeout` gets
  408.
- **Connections:** connections beyond `max_connections` are refused.

Hotspur adds the limits that need the app:

- **Busy server:** beyond `max_requests` handlers running at once, a request
  gets 503 with `Retry-After: 1`.
- **Long handlers:** a handler running past `handler_timeout` is stopped,
  and the request gets 503.
- **Route limits:** `route.limit_body(bytes)` accepts less on one route,
  checking the declared length and then the body (413).

Hotspur's own refusals use the app's error pages, or problem details for
JSON clients. The listener's are status-only. The limits behave the same
over HTTP/1.1 and HTTP/2. Set `max_requests` or `handler_timeout` to 0 to
turn them off.
