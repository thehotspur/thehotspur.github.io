---
layout = "guide"
title = "Security"
order = 13
slug = "security"
description = "Hotspur's defaults protect an app without configuration: signed sessions, CSRF checks, request limits and security headers."
---

<!-- SPDX-License-Identifier: Apache-2.0 -->

Hotspur's defaults protect an app without configuration: signed sessions,
CSRF checks on forms, same-site checks on sockets and streams, request
limits, and security headers on every response.

## What Hotspur does for every app

- **Sessions** are signed with `SECRET_KEY_BASE`, and server-side sessions
  hold only a random ID in the cookie. Rotate a session on sign-in.
- **Forms** carry a CSRF token in a hidden field and a same-site cookie;
  a post without both, or from another site, is refused.
- **Streams, channels and live views** refuse pages from other sites.
- **Uploads** go to a private folder and never use the client's file name
  as a path.
- **Errors** in production show only the status: no paths, source,
  headers or values.
- **Responses** carry `X-Content-Type-Options`, `Referrer-Policy` and
  `X-Frame-Options`, and HTTPS responses in production carry
  `Strict-Transport-Security`.

The signing key is described in the sessions guide.

## Behind a reverse proxy

Behind a proxy that ends TLS, set `[server] trust_proxy = true` so that
sessions, CSRF checks and WebSocket origin checks see the browser's
`https` address. Hotspur then believes the first `X-Forwarded-Proto` and
`X-Forwarded-Host`. Turn it on only when every request comes through the
proxy; keep `[server] host` on loopback or a private network.

Every response carries `X-Content-Type-Options: nosniff`,
`Referrer-Policy: strict-origin-when-cross-origin` and
`X-Frame-Options: SAMEORIGIN`, unless the app set its own. HTTPS responses
in production also carry `Strict-Transport-Security`.
`Planning/SECURITY.md` has the full security review.
