---
layout = "guide"
title = "Jobs, mail and storage"
order = 9
slug = "jobs-and-mail"
description = "Work that should not hold up a request runs later as a job, and mail goes out through jobs."
---

<!-- SPDX-License-Identifier: Apache-2.0 -->

Work that should not hold up a request runs later as a job. Mail goes out through jobs, and files are kept on disk or in a bucket.

## Background jobs, mail, and storage

Three standalone packages handle work that happens outside a request. None
of them depends on Hotspur, so a plain Pooka program can use them too:

- **Chore** (`chore`) is a durable SQLite job queue with delayed,
  recurring and retried jobs, and a supervised OTP worker.
- **Mailbag** (`mailbag`) renders mail from Tuck templates, queues it with
  Chore, and delivers it through `mailbag/webhook` or a local `Preview`
  outbox.
- **Keepsake** (`keepsake`) keeps completed uploads under checked keys, on local
  disk (`keepsake.Local`) or in an S3-compatible bucket (`keepsake/s3.Bucket`).

Initialize `chore.Store("storage/jobs.sqlite3")` at startup and add
`chore.worker(name, store, schedules, handle)` to the application's worker
list. A handler that returns `Error` or crashes is logged with the job ID,
kind, attempt and reason, and retried until its attempt limit. The worker is
an ordinary supervised child, so the same one can run in a process with no
HTTP listener: start it under `supervisor.start` from a module of its own
(`pooka run -m worker`) and leave it out of the web app's worker list. Both
processes share the queue file. Bookshop does this; see its README.

Queue mail with `mailbag.enqueue(store, id, message, due)` and hand jobs of
kind `"mail"` to `mailbag.deliver(adapter, job)` in your worker. In
development, deliver to a `mailbag.Preview(path)` and mount the development
tools with it:

```pooka
module main

import hotspur as app
import mailbag
import pooka/http
import backstage

main() {
  let routes = [app.get("/", fn(_request) { http.text(200, "Bookshop") })]
  let routes = backstage.mount_with_mail(
    "/dev",
    "/docs",
    "Bookshop",
    routes,
    app.Environment.Development,
    mailbag.Preview("build/outbox.sqlite3")
  )
  assert routes != []
}
```

`/dev/mail` then lists every delivered message, with a page for each that
shows its headers, plain text, HTML source and the HTML itself, rendered in
a sandboxed frame that allows no scripts and no outside requests.

`upload.keep` moves an upload to a path you choose; for a store, pass
`uploaded.path` to a `keepsake.Store`'s `put(key, source)`, which takes
ownership of the file and never replaces an existing key. Accept
`keepsake.Store` rather than a concrete store, and an app can switch between
local disk and a bucket with configuration. Each package's documentation
has the details.
