---
layout = "guide"
title = "Uploads and storage"
order = 8
slug = "uploads"
description = "Files arrive on disk as they are sent, under limits, and the app keeps the ones it wants."
---

<!-- SPDX-License-Identifier: Apache-2.0 -->

Files arrive on disk as they are sent, under limits, and the app keeps the ones it wants.

## Uploads

Declare a route that takes files with `app.upload`, or call
`accept_uploads()` on another route. Hotspur reads the
`multipart/form-data` body as it arrives and streams each file to disk, so a
large upload never sits in memory and a slow disk slows the client down.

The action sees the text fields as an ordinary form, so `form.submit` and
its CSRF check work as usual. The files come from `upload.files(request)` or
`upload.file(request, "cover")`, each with the client's filename and content
type (both untrusted), its size, and a path inside a private folder for this
request. Move a file you want to keep with `upload.keep(file, destination)`.
It never replaces an existing file, and never uses the client's filename
unless you put it in the destination yourself. Everything not kept is
deleted when the action returns, fails or is stopped.

```pooka
module main

import hotspur as app
import hotspur/form
import hotspur/upload
import hotspur/view
import pooka/http

// Keep a JPEG cover under the book's ID; refuse anything else.
cover(request: http.Request, params: app.Params) -> http.Response {
  form.submit(request, fn(_fields) {
    let assert Some(id) = params.get("id")
    match upload.file(request, "cover") {
      Some(image) if image.content_type == "image/jpeg" -> match upload.keep(
        image,
        "storage/covers/" + id + ".jpg"
      ) {
        Ok(Nil) -> http.redirect("/books/" + id)
        Error(_) -> view.error_page(409)
      }
      _ -> view.error_page(422)
    }
  })
}

main() {
  let route = app.upload_named("/books/:id/cover", cover).limit_body(5242880)
  assert route.accepts_uploads()
}
```

Uploads are refused while they arrive:

- **413:** the body passes the route's limit, which is `[uploads] max_bytes`
  unless `limit_body` sets one, or the upload has too many files or parts.
  A declared length over the limit is refused before the body is read.
- **415:** the body is not `multipart/form-data`.
- **400:** the body is malformed.
- **403:** a browser request comes from another site.
- **503 with `Retry-After`:** `max_concurrent` uploads are already arriving.
- **507:** the files in progress would pass `max_disk`.

The whole upload must also arrive within `[limits] request_timeout`, so
raise it for large files. Upload folders, and kept files, are readable by
the server's user only. Files stay out of `public/` unless the app moves
them there and changes their mode itself.

If a client disconnects mid-upload, its files are removed once the next
read times out. When a server stops without cleaning up, the next start
removes folders older than any upload could last.

With an upload route, the listener's body limit rises to the largest upload.
Other routes still refuse bodies over `[limits] max_body` as they arrive.
