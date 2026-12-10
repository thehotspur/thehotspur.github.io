---
layout = "guide"
title = "Models and Norman"
order = 4
slug = "models"
description = "Norman maps tables to Pooka classes, and Hotspur generates models with their migrations and tests."
---

<!-- SPDX-License-Identifier: Apache-2.0 -->

Norman maps tables to Pooka classes. Hotspur generates models, their migrations and tests, and runs migrations for you.

## Generate a Norman model

```sh
hotspur generate model Draft id:int title:string
```

The first field is the lookup key, a required `int` or `string`. The command generates the class, mapping,
and typed row decoder for the scaffold field types above. It also generates paired migrations and a model test. Use `hotspur generate scaffold` to generate the migration,
routes, and views together.

## Scaffold fields

A scaffold declares its fields once, as `name:type`, with `:optional` to
allow an empty value:

| Type | SQLite | Form input | JSON |
| --- | --- | --- | --- |
| `string` | `TEXT` | text | string |
| `text` | `TEXT` | textarea | string |
| `int` | `INTEGER` | number | integer |
| `float` | `REAL` | number | number |
| `bool` | `INTEGER`, 0 or 1 | checkbox | boolean |
| `date` | `TEXT`, `YYYY-MM-DD` | date | string, `format: date` |

A `bool` is never required, because an unticked box sends nothing.
An HTML scaffold generates a migration, a typed Norman model, a controller,
routes, views and a model test. The form view passes each field's label, value
and error to an editable `_field.tuck.html` partial in the resource's views
directory. Change that partial to customize how the resource renders fields.

At runtime, `hotspur/resources` decodes forms and JSON, supplies display values
and form errors, and describes the API in OpenAPI.

In a Hotspur `.tuck.html` view, put a form tag and its closing tag on
their own lines. The view supplies `action` and the CSRF `token`.

```html
<% form patch>
  <input name="title" value="{{ values.title }}">
  <button>Save</button>
<% endform>
```

Use `<% form>` for POST and `<% form delete>` for DELETE. For PATCH and
DELETE, add `form.OverrideWrites` to the application's middleware with
the form's path prefix and body limit. It checks CSRF before changing a
browser POST to the method that the route expects.

Names follow the model. `BlogEntry` becomes the module `blog_entry`, the
table and path `blog_entries`, and the label "Blog entry". Scaffolds do not
generate references yet; use `hotspur generate model` for a foreign key.

Scaffolds include paired SQL migrations. Each run prints one line per file:
`create`, `identical` when the file already has the generated content, or
`conflict` when it differs. Nothing is written until every conflict is
settled. In a terminal you are asked about each conflict: yes, no, all or
quit. Elsewhere the command stops and lists them. `--skip` keeps conflicting
files and `--force` replaces them. `--pretend` prints the plan and writes
nothing; combine it with `--skip` or `--force` to preview that choice.
Running a scaffold again compares with its first migration instead of adding
another. A resource that is already registered is reported as `identical`
in `routes.pooka` rather than registered twice. Scaffolded database operations use Norman through its
Sqliter adapter. 

## Models with relationships

```sh
hotspur generate model Author id:int name:string
hotspur generate model Editor code:int name:string
hotspur generate model Book isbn:string title:string author_id:references:authors.id editor_code:references:editors.code
```

The first field is the primary key. A `references:table.column` field
stores an integer foreign key. The Bookshop
shows how to use those models together.

HTML scaffolds generate Tuck pages. API scaffolds generate JSON collection
and resource endpoints under `/api/` using GET, POST, PATCH and DELETE.
A PATCH body may send only the fields it changes; `null` empties an optional
field. Apps scaffolded before field lists existed keep working through
`hotspur/crud` and `hotspur/api_crud`.

## SQLite files and database tasks

New apps store SQLite databases under `storage/`, and the generated ignore
rules keep them and their sidecars out of Git. The test configuration uses
an in-memory database. `hotspur db` commands and `start migrate` work with
SQLite. With PostgreSQL or MySQL they say so, and you run migrations with
that database's own tools.
