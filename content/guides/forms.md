---
layout = "guide"
title = "Forms and validation"
order = 5
slug = "forms"
description = "Browser forms post fields that Hotspur reads, checks for a CSRF token, and hands to your action as typed values or a list of problems."
---

<!-- SPDX-License-Identifier: Apache-2.0 -->

Browser forms post fields that Hotspur reads, checks for a CSRF token, and hands to your action as typed values or a list of problems.

## Browser forms

Use `form.submit(request, action)` for URL-encoded form writes. It checks
the media type, caps the request at 64 KiB and 128 fields, and verifies
the CSRF cookie and token before calling the action. Use
`form.submit_with_limit` to choose a different byte limit. Validate the
decoded fields with `form.validate` to retain submitted values and field
errors.

HTML scaffolds include the hidden token and set a SameSite cookie.
For an older scaffold, add the following input inside both the edit/create
form and the delete form:

```html
<input type="hidden" name="_csrf" value="{{ csrf }}">
```
