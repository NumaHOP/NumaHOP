# API design guidelines

The OpenAPI specification is located in `src/main/resources/openapi/`.

The resources in this guide (authors, books, chapters, genres) are illustrative. They show the
rules; the names of NumaHOP resources are chosen when each module is specified.

## (API 1) Specification

### (API 1.1) Specification first OpenAPI 3.1

The API specification follows the [OpenAPI 3.1 specification][oas_spec]. A spec first approach is taken.
This allows to not break the contract without changing the spec first.

### (API 1.2) File organization

| Path                          | Content                                                                                          |
| ----------------------------- | ------------------------------------------------------------------------------------------------ |
| `openapi.yaml`                | Root: info, security, the paths with their path-level parameters, and the registry of components |
| `paths/<module>/<op>.yaml`    | One operation per file, organized by modules                                                     |
| `components/<module>/*.yaml`  | Component schemas organized by modules                                                           |
| `components/common/*.yaml`    | Components shared by every module                                                                |
| `components/responses/*.yaml` | Error responses shared by every operation (API 6.2)                                              |
| `config-*.yaml`               | configuration for the code generators                                                            |

-   `<module>` is the collection name (`books`, `authors`).
-   `<op>` is the operationId without the resource, in kebab-case, with `-by-id` appended when the
    path contains `{id}`:

    | Operation                  | operationId       | File                                  |
    | -------------------------- | ----------------- | ------------------------------------- |
    | `GET /books`               | `searchBook`      | `paths/books/search.yaml`             |
    | `POST /books`              | `createBook`      | `paths/books/create.yaml`             |
    | `GET /books/{id}`          | `getBook`         | `paths/books/get-by-id.yaml`          |
    | `PUT /books/{id}`          | `updateBook`      | `paths/books/update-by-id.yaml`       |
    | `PUT /books/{id}/cover`    | `updateBookCover` | `paths/books/update-cover-by-id.yaml` |
    | `POST /books/bulk`         | `bulkBook`        | `paths/books/bulk.yaml`               |
    | `POST /books/{id}/publish` | `publishBook`     | `paths/books/publish-by-id.yaml`      |

-   `openapi.yaml` lists every path and points each method to its file. Parameters shared by all the
    operations of a path (`{id}`) are declared there, at the path level.
-   A component goes in the module of the resource it describes (`AuthorReference` in
    `components/authors/`), even when another module uses it.
-   Every component must be registered in the root `components`.

### (API 1.3) Naming of spec artifacts

| Element                      | Rule                                                                                                                                                                     | Example                                                                                                                                           |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| Tags                         | camelCase singular                                                                                                                                                       | `book`, generating `BookApi`                                                                                                                      |
| operationId                  | `<op><Resource>[<SubResource>]`, resource singular                                                                                                                       | `searchBook`, `getBook`, `createBook`, `updateBook`, `deleteBook`, `bulkBook`, `getBookCover`, `publishBook`                                      |
| Request and response schemas | `<Op><Resource>[<SubResource>]<Direction>`. `<Op>` is `Search`, `Get`, `Create`, `Update`, `Delete`, `Bulk` or the action name; `<Direction>` is `Request` or `Response` | `SearchBookResponse`, `GetBookResponse`, `CreateBookRequest`, `UpdateBookRequest`, `BulkBookRequest`, `PublishBookRequest`, `PublishBookResponse` |
| Resource schemas             | No prefix                                                                                                                                                                | `Book`, `BookSummary`, `BookStatus`                                                                                                               |
| Relation in schemas          | `<Resource>Reference` (API 3.3)                                                                                                                                          | `AuthorReference`, `BookReference`                                                                                                                |

A resource schema is never the body of an operation: the body is always a schema named after the
rule above. Resource schemas still exist, and the response bodies are composed from them (API 1.4). For
example, `GetBookResponse` is built `allOf` `Book`.

### (API 1.4) Composing schemas

Shared fields are factored with `allOf`, smallest object first, within two separate chains:

| Chain | Composition                                                | Used for       |
| ----- | ---------------------------------------------------------- | -------------- |
| Read  | `<Resource>Reference` → `<Resource>Summary` → `<Resource>` | Responses      |
| Write | `Update<Resource>Request` → `Create<Resource>Request`      | Request bodies |

-   **A schema of one chain never composes a schema of the other.** The resource has read-only
    fields and its relations as references; the requests have their relations as `<name>Id`
    (API 3.3, API 3.6). The fields present on both sides are declared twice.
-   **The generator flattens `allOf`.** Every composed schema becomes a class with the fields
    copied, without inheritance: the classes share no type. Every schema referenced by the spec
    generates a class, even if no operation uses it. A schema that only factors fields is worth
    it only when many schemas share it (`AuditFields`), not for a few fields of one resource.
-   **`required` sits in the same `allOf` branch as the property.** Otherwise the generator makes
    the field optional.
-   **A closed composed schema uses `unevaluatedProperties: false`**, never
    `additionalProperties: false`: the latter closes each branch on its own fields, so the branches
    reject each other.

### (API 1.5) License

`info.license` is `AGPL-3.0-or-later`.

## (API 2) URLs

### (API 2.1) Base URL

`/api/rest`. The `/api/` prefix keeps the routes behind the existing Spring Security rules
(`/api/**` is authenticated).

The path carries no version: the API evolves without breaking its clients (API 9).

| Prefix        | Content                                                                         |
| ------------- | ------------------------------------------------------------------------------- |
| `/api/rest`   | This API                                                                        |
| `/api/legacy` | The API that predates this guide. No compatibility promise: it changes or goes. |
| `/api_int`    | Controllers that are not part of a public API                                   |

The legacy API is served under `/api/rest` until it moves to `/api/legacy`. That move comes
before the first endpoint of this API.

### (API 2.2) Collections and items

Collections are kebab-case plural nouns: `/books`, `/authors`, `/literary-awards`. An item is
`/<collection>/{id}`.

The item of a top-level collection is always `{id}`. The item of a nested child is
`{<child>Id}`, singular camelCase (`/books/{id}/chapters/{chapterId}`, API 2.4).

### (API 2.3) One route, one functionality

Each functionality has exactly one route, and each route does exactly one thing.

1. **Reading.** A resource has one canonical URL: its collection and its item (API 2.2), or its
   nested path if it is a child (API 2.4). Resources related to another one are listed by
   filtering their own collection on the relation: `GET /<collection>?<relation>Id=<id>`.
2. **Acting.** The action is carried by the method and the path, never by the query string:
   the CRUD methods on the collection or the item (API 4.1), or a verb action
   `POST /<collection>/{id}/<verb>` (API 4.2). When the action targets one item, its id is in
   the path.
3. **Asking about the state.** The state of a resource (published, archived, valid…) is a field
   of the resource, read with `GET /<collection>/{id}`.

| Functionality                     | Route                               | Rule |
| --------------------------------- | ----------------------------------- | ---- |
| List the books of an author       | `GET /books?authorId=<id>`          | 1    |
| Read a book                       | `GET /books/{id}`                   | 1    |
| Publish a book                    | `POST /books/{id}/publish`          | 2    |
| Archive an author                 | `POST /authors/{id}/archive`        | 2    |
| Check whether a book is published | field `status` of `GET /books/{id}` | 3    |

### (API 2.4) Nesting

A path may be nested under an item only in these two cases:

1. **A part of the resource**: it belongs to one resource, has no id of its own,
   and exists at most once per resource. It is either a group of the resource's
   fields read and written together, or a single object attached to the
   resource, such as a file. Examples: `/books/{id}/cover`,
   `/authors/{id}/portrait`.
2. **A child that only exists through its parent**: the chapters of a book. If the child
   also has a top-level `GET /<child>`, it cannot be nested. A nested child has
   no children of its own: a path holds at most two levels of collections. A
   child that needs its own children becomes a top-level collection, filtered by
   its parent (`GET /<child>?<parent>Id=…`). A nested child may still carry parts
   and actions.

Allowed: `/<parent>/{id}/<child>/{childId}`, `/<parent>/{id}/<child>/{childId}/<part>`.

Disallowed: `/<parent>/{id}/<child>/{childId}/<grandchild>[/{grandchildId}]`.

## (API 3) Resource modeling

### (API 3.1) Field naming

| Element                | Rule                                                                                                      | Example                             |
| ---------------------- | --------------------------------------------------------------------------------------------------------- | ----------------------------------- |
| Properties, parameters | camelCase                                                                                                 | `originalTitle`                     |
| Primary key            | `id`, an opaque string: clients never parse it                                                            |                                     |
| Relation, read         | `<name>`, a `<Resource>Reference` (API 3.3)                                                               | `author`, `genre`                   |
| Relation, write/filter | `<name>Id`, of the same type as the `id` it refers to                                                     | `authorId`, `genreId`               |
| Audit fields           | `createdAt`, `lastModifiedAt`, `createdBy`, `lastModifiedBy`                                              |                                     |
| Lifecycle              | Field `status`, enum `<Resource>Status`; a resource has either a `status` or an `active` flag, never both | `BookStatus`                        |
| Booleans               | Adjective or participle, no `is` prefix; `has<Noun>` for derived existence                                | `active`, `archived`, `hasChapters` |
| Enum values            | UPPER_SNAKE, in English                                                                                   | `PUBLISHED`, `OUT_OF_PRINT`         |

Ids are declared `type: string`, without a `format`: the spec promises no format, so the server
may change it without breaking clients (API 9.3).

### (API 3.2) Dates

Timestamps (audit fields, the time a book was published) are `date-time`. Date-only domain fields (a birth date)
and the range filters (API 5.6) are `date`.

Both are written in ISO 8601 form, which is what the OpenAPI formats expect:

| Format      | Shape                                | Example                                                 |
| ----------- | ------------------------------------ | ------------------------------------------------------- |
| `date-time` | `YYYY-MM-DDThh:mm:ss[.fff]` + offset | `2026-09-30T14:05:00Z`, `2026-09-30T16:05:00.250+02:00` |
| `date`      | `YYYY-MM-DD`                         | `2026-09-30`                                            |

A `date-time` always carries its offset (`Z` or `±hh:mm`): `2026-09-30T14:05:00` alone is
invalid. Fractional seconds are optional. A timestamp stored without an offset is converted with
the time zone of `numahop.time-zone` (API 8).

### (API 3.3) Relations

-   **Reference schema.** Each resource that is the target of a relation has a
    `<Resource>Reference` schema: `{id, label}`, nothing else. `label` is the display name of
    the resource, computed by the server.
-   **Read.** In a response, both in `<Resource>` and in `<Resource>Summary`, a relation is a
    field `<name>` of type `<Resource>Reference` (`author`, `genre`, `book`). A reference never
    embeds a summary or a full resource: following a relation never pulls the related
    resource's own relations.
-   **Write and filter.** In a request body and in query parameters, a relation is the
    `<name>Id` field (`authorId`, `genreId`, `bookId`) (API 3.6, API 5.2). The reference is
    read-only and never appears in a request.
-   A child that only exists through its parent may be nested under it, under the conditions of
    API 2.4.

Simplified example of a book in a response:

```json
{
    "id": "0b8e4a7d-5c3f-4f21-8d6e-9a1b2c3d4e5f",
    "label": "Around the World in Eighty Days",
    "author": { "id": "6f1c2b9e-3d4a-4e8b-9a7c-1b2d3e4f5a60", "label": "Jules Verne" },
    "genre": { "id": "c4d5e6f7-1a2b-4c3d-8e9f-0a1b2c3d4e5f", "label": "Adventure" }
}
```

The same book in the body of `PUT /books/{id}`: the writable fields only, relations as `<name>Id`:

```json
{
    "label": "Around the World in Eighty Days",
    "genreId": "c4d5e6f7-1a2b-4c3d-8e9f-0a1b2c3d4e5f"
}
```

### (API 3.4) Summaries and full resources

A search returns a page of `<Resource>Summary` (or of `<Resource>`, see 1); `GET /<collection>/{id}`
returns the full `<Resource>`.

1. At most one summary per resource. A resource whose full schema holds nested collections
   always has a summary (see 3).
2. Summary ⊂ full: every field of the summary exists in the full schema with the same name and type.
3. The summary carries the id, the label, the `etag` (API 4.10), the fields shown in list columns
   and used to sort or filter, and the relations as `<Resource>Reference` (API 3.3). Never nested
   collections.
4. Composition (API 1.4): `<Resource>Summary` is built `allOf` `<Resource>Reference`, and
   `<Resource>` is built `allOf` `<Resource>Summary` (or `<Resource>Reference` when there is no
   summary).
5. No `fields=` or `view=` parameter for now. `fields=label,status` would let the client choose
   the fields of each item (only those two would be present); `view=full` would let it choose
   between predefined shapes, such as the summary and the full resource. Both make the shape of
   a response depend on the query: it no longer matches one schema, and every declared field is
   no longer present (API 4.1). If such a need comes, it would rather be an operation on the
   collection, like a bulk operation (API 4.3): for example `POST /<collection>/query`, whose body
   names the filters and the fields, and whose response has a schema of its own.

### (API 3.5) Page envelope

`content` holds the `<Resource>Summary` items, or the full `<Resource>` items when the resource has
no summary (API 3.4):

```json
{
    "content": [{ "id": "0b8e4a7d-5c3f-4f21-8d6e-9a1b2c3d4e5f", "label": "Around the World in Eighty Days" }],
    "page": { "number": 0, "size": 20, "totalElements": 134, "totalPages": 7 }
}
```

### (API 3.6) Request bodies

-   **Strict.** An unknown field answers `400 Bad Request` (`errors[].code = UNKNOWN_FIELD`, with `in = body` and `field`, API 6.2).
-   **No read-only fields in requests.** Request schemas do not contain `id`, the audit fields, or
    relations that cannot be written. For example, `UpdateBookRequest` has no `authorId`, because
    a book cannot change author. Sending such a field is an unknown field.
-   **The path is the identity.** In an operation on an item (`/<collection>/{id}…`), the `{id}` of
    the path is the only id: the request body never carries one. Only operations on a collection,
    such as a bulk operation (API 4.3), carry ids in the body.

## (API 4) Operations

### (API 4.1) CRUD

| Operation | Route                | Method   | Returns                                 |
| --------- | -------------------- | -------- | --------------------------------------- |
| Search    | `/<collection>`      | `GET`    | A page of summaries (API 3.4, API 3.5)  |
| Create    | `/<collection>`      | `POST`   | No body; `Location` of the new resource |
| Get       | `/<collection>/{id}` | `GET`    | `Get<Resource>Response`                 |
| Update    | `/<collection>/{id}` | `PUT`    | No body                                 |
| Delete    | `/<collection>/{id}` | `DELETE` | No body                                 |

`PUT` replaces all the writable fields of the resource. Status codes are in API 6.1.

Presence of the fields:

-   **In a `PUT`, a missing writable field takes its default value**, declared with `default` in
    the spec. A writable field without a default is `required`.
-   **`null` clears a field.** Only fields declared nullable (`type: [string, "null"]`) accept it.
-   **A response sends every field its schema declares.** An empty value is `null`, never an
    omitted field: absence carries no meaning.
-   **A writable field added after the first release is optional**, and its default reproduces the
    behavior from before the field existed. A client written before the field keeps working
    (API 9.1).

### (API 4.2) Sub-resources and actions

| Change                                       | Shape                                                         | Returns                                              |
| -------------------------------------------- | ------------------------------------------------------------- | ---------------------------------------------------- |
| Idempotent, the client chooses the new value | Noun sub-resource: `GET`, `PUT`; `DELETE` if it can be absent | The part (`GET`); no body (`PUT`, `DELETE`)          |
| Cascading effects: other resources change    | Verb action: `POST /<collection>/{id}/<verb>`                 | The updated resource; `202` if the operation is long |

Examples:

-   `PUT /books/{id}/cover`, `DELETE /books/{id}/cover`
-   `POST /books/{id}/publish`: it also publishes the chapters of the book
-   `POST /authors/{id}/archive`: it also archives the books of the author

Create a sub-resource only when a screen edits that part on its own; otherwise the full `PUT`
covers it. A field exposed as a sub-resource is not part of `Update<Resource>Request`: it is
written through its sub-resource only.

`PUT` is reserved for updates without side effects on other resources, on the resource (API 4.1)
or on one of its parts: it stores the values the client sends. The server may only fill the fields
it maintains itself, such as the audit fields. An update that changes other resources is a verb
action. A state transition is therefore always an action, never
a `PUT` or `PATCH` of `status`: it has effects beyond the resource, and `status` is read-only.

### (API 4.3) Bulk operations

-   Route: `POST /<collection>/bulk`, body `Bulk<Resource>Request`.
-   One `operation` per request:

    | `operation`                             | Body                                                        |
    | --------------------------------------- | ----------------------------------------------------------- |
    | `create`                                | `items[]` of `Create<Resource>Request`                      |
    | `update`                                | `items[]` of `Update<Resource>Request` plus `id` and `etag` |
    | `delete`                                | `items[]` of `{id, etag}`                                   |
    | Module-specific action (e.g. unlinking) | Defined when the module is specified                        |

-   A bulk operation is always a long operation: it answers `202 Accepted` (API 6.1). Each item
    succeeds or fails on its own; how the client reads the results is an open question.
-   Before accepting the bulk operation, the server checks the JSON structure and the number of
    items only. A failure answers `400 Bad Request`; too many items is `MAX_ITEMS`, with the limit
    in `params`.
-   The existence of the ids is checked item by item while the operation runs: an unknown id fails
    its item with a not-found error entry (API 6.2), the per-item equivalent of `404 Not Found`. The
    other items are still processed.
-   The maximum number of items is a setting (API 8).

### (API 4.4) Files

A file or another representation is a sub-resource (`GET /books/{id}/cover`). The format is chosen by
the `Accept` header only (`text/csv`, `application/pdf`…); an unsupported format answers `406 Not Acceptable`. The
format is never in the path (`/csv/{id}`) or in a query parameter.

Sending a file:

| Case                                  | Request                                                                                                     | Returns                    |
| ------------------------------------- | ----------------------------------------------------------------------------------------------------------- | -------------------------- |
| A file that is a part of the resource | `PUT /books/{id}/cover`, the raw bytes as body, the file's own `Content-Type`                               | `204 No Content`           |
| A child made of a file and metadata   | `POST /books/{id}/illustrations` as `multipart/form-data`: a `metadata` part (JSON, API 3.6), a `file` part | `201 Created` + `Location` |

-   The file name comes from the path, or from the `file` part.
-   A file larger than the limit (API 8) answers `413 Content Too Large`; a file type the
    endpoint does not handle answers `415 Unsupported Media Type`.

### (API 4.5) Reports

A report is an aggregate, not a list of resources: `GET /reports/{id}` with filters, JSON or
CSV through `Accept`.

A list of resources is never a report: it is a search on the collection, with filters.

### (API 4.6) History

| Kind                     | Shape                                             |
| ------------------------ | ------------------------------------------------- |
| History of one resource  | `GET /<collection>/{id}/revisions[/{revisionId}]` |
| Changes across resources | `GET /changes?type=…` (paginated)                 |

### (API 4.7) Reference data

Read-only vocabularies are served as `GET /<vocabulary>`, e.g. `/genres`,
`/languages`. They are not paginated: the response is a bare JSON array, without the page
envelope (API 3.5). The order of the array is fixed and documented (the domain order, or by
`label`); there is no `sort` parameter.

### (API 4.8) Only the operations the domain allows

A module exposes only the operations its domain allows. No operation is declared
just to answer `405 Method Not Allowed`.

For example, chapters are created by importing a manuscript, so
`/books/{id}/chapters` has no `POST` and no `DELETE`; withdrawing a chapter
goes through an action (API 4.2).

### (API 4.9) PATCH

`PATCH` is discouraged as it leads to unintuitive APIs and its implementation is
hard to do correctly. Most of its use cases are already covered by the
sub-resources and actions. However if a `PATCH` endpoint would be implemented it
should follow [JSON Patch (RFC 6902)][rfc6902]: the body (`application/json-patch+json`) is a
list of operations (`add`, `remove`, `replace`, `move`, `copy`, `test`), each targeting a field
by its path, applied in order and atomically.

```json
[
    { "op": "replace", "path": "/label", "value": "Around the World in Eighty Days" },
    { "op": "remove", "path": "/description" }
]
```

### (API 4.10) Concurrent changes

Two clients that change the same resource must not overwrite each other without knowing it. The
API uses the HTTP preconditions:

-   `GET` on an item returns an `ETag`. The tag stands for the writable state of the resource: the
    fields of its `Update<Resource>Request`. A change to a field the server maintains (a status,
    the date of an export) does not change it, so a background task does not make a client's
    change fail. How the tag is computed is left to the implementation.
-   A part (API 2.4) has its own tag, for its own writable state: changing the cover of a book does
    not change the tag of the book, and the reverse.
-   `PUT` and `DELETE` require `If-Match` with that tag. A missing header, or `If-Match: *`,
    answers `428 Precondition Required` (`PRECONDITION_REQUIRED`). A tag that is no longer current
    answers `412 Precondition Failed` (`VERSION_MISMATCH`), with no resource in the body: the
    client reads the resource again with `GET`.
-   Actions (API 4.2) do not require `If-Match`: the `status` of the resource guards them (API 6.1).
-   The server compares tags without their `W/` prefix: a proxy that compresses the response turns
    `"abc"` into `W/"abc"`, and a strict comparison would make every write fail.

The tag appears in a body in two places only: the `etag` of a summary (API 3.4), which a list uses
for `DELETE` without reading the item first, and the items of a bulk `update` or `delete` (API 4.3).
A bulk item whose tag is no longer current fails with `VERSION_MISMATCH`; the others are processed.

## (API 5) Query parameters

### (API 5.1) Semantics

| Case                               | Meaning                         |
| ---------------------------------- | ------------------------------- |
| Parameter absent                   | No filter                       |
| Repeatable parameter repeated      | OR between the values (API 5.3) |
| Non-repeatable parameter repeated  | `400 Bad Request`               |
| Different parameters               | AND                             |
| Empty value (`?status=`)           | `400 Bad Request`               |
| Parameter not declared in the spec | `400 Bad Request`               |

Why undeclared parameters are rejected: an unknown parameter is almost always a typo or a filter
the endpoint does not have. If the server ignored it, `GET /books?authorID=…` (wrong case)
would return the books of every author, and the client would not notice. A `400` makes the
mistake visible on the first call.

> **Note.** These checks are not the Spring default. Spring ignores undeclared parameters,
> converts an empty value to `null` (so `?status=` silently means "no filter"), and accepts a repeated
> non-repeatable parameter without error. Rejecting them requires a `HandlerInterceptor` on
> `/api/rest/**` that compares the request parameters with the `@RequestParam` of the target method
> in `preHandle`. Parameters resolved outside `@RequestParam`, such as a `Pageable`, must be
> declared to it explicitly.

### (API 5.2) General parameters

When a module has one of these concepts, it uses this name:

| Concept           | Name                                                                     | Rule                                                         |
| ----------------- | ------------------------------------------------------------------------ | ------------------------------------------------------------ |
| Free text         | `q`                                                                      | Each module documents the fields searched                    |
| Page              | `page`                                                                   | API 5.4                                                      |
| Page size         | `size`                                                                   | API 5.4                                                      |
| Sort              | `sort`                                                                   | API 5.5                                                      |
| Relation          | `authorId`, `genreId`, `bookId`…                                         | Filter name = property name                                  |
| Known ids         | `id`                                                                     | Repeatable                                                   |
| Lifecycle         | `status`                                                                 | Enum of the resource (API 3.1)                               |
| Active            | `active`                                                                 | API 5.7                                                      |
| Audit dates       | `createdAtFrom`, `createdAtTo`, `lastModifiedAtFrom`, `lastModifiedAtTo` | API 5.6                                                      |
| Other date ranges | `<field>From`, `<field>To`                                               | Named after the real field: `birthDateFrom`, `publishedAtTo` |

Module-specific parameters follow the same naming rules.

### (API 5.3) Multi-valued parameters

A filter is repeatable only where a screen needs a multi-select. Arrays are serialized with
`style: form`, `explode: true`, stated explicitly: `?genreId=a&genreId=b`.

### (API 5.4) Pagination

`page` is zero-based, default 0. `size` goes from 1 to 1000, default 20.

`page`, `size` and `sort` (API 5.5) exist on every paginated search, and only there. Reads of
one item or of a part return a single object; reference data (API 4.7) is not paginated.

### (API 5.5) Sort

`sort=-createdAt,label`: comma-separated keys, applied in order; `-` before a
key sorts it descending. The keys are public property names, listed per
endpoint; the server maps them to the persistence paths. An unknown key answers
`400 Bad Request`. A relation key is the name of the relation (`author`) and sorts by
the `label` of its reference (API 3.3).

Each search documents its default order, used when `sort` is absent. The server always adds `id`
as the last key, so that items with equal values keep the same order from one page to the next.

### (API 5.6) Date ranges

A range is a `<field>From` / `<field>To` pair of type `date`. Both bounds are
inclusive: `To` includes the whole day. A bare `from` / `to` is not allowed: a
range is always named after its field.

Days are those of the time zone set by `numahop.time-zone` (API 8). On a `date-time` field,
`createdAtFrom=2026-09-30` starts at midnight in that time zone and `createdAtTo=2026-09-30` ends
at the last instant of that day.

### (API 5.7) Booleans

Absent means no filter; `true` and `false` filter strictly. Boolean filters have
no default.

## (API 6) Status codes and errors

### (API 6.1) Status codes

| Case                                                                             | Code                                                           |
| -------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| Create                                                                           | `201 Created` + `Location`, no body                            |
| Get, sub-resource read, action                                                   | `200 OK`                                                       |
| Update, sub-resource write                                                       | `204 No Content`                                               |
| Delete                                                                           | `204 No Content`                                               |
| Unknown id, resource the user may not see (API 7.2), absent sub-resource         | `404 Not Found`                                                |
| Delete of a resource in use                                                      | `409 Conflict`                                                 |
| Action not allowed by the resource's own `status`                                | `409 Conflict`                                                 |
| Create, update or action whose condition on other resources or on the body fails | `422 Unprocessable Content`                                    |
| Invalid request (query or body)                                                  | `400 Bad Request`                                              |
| Not logged in / not allowed                                                      | `401 Unauthorized` / `403 Forbidden`                           |
| Long operation or bulk accepted                                                  | `202 Accepted`, the response tells how to follow the operation |
| `PUT` or `DELETE` without `If-Match`, or with `*` (API 4.10)                     | `428 Precondition Required`                                    |
| `If-Match` tag no longer current (API 4.10)                                      | `412 Precondition Failed`                                      |
| Unsupported `Accept`                                                             | `406 Not Acceptable`                                           |
| File larger than the limit                                                       | `413 Content Too Large`                                        |
| File type not handled                                                            | `415 Unsupported Media Type`                                   |

For example, publishing a book that is already published answers `409`: its own `status` forbids
it. Publishing a book that has no chapter answers `422`: the book's status allows it, but a
condition on other resources fails.

### (API 6.2) Error format

Every error has the media type `application/problem+json` and the `Problem` schema:

| Field      | Content                                                       |
| ---------- | ------------------------------------------------------------- |
| `type`     | URI identifying the kind of problem; `about:blank` by default |
| `title`    | Short, human-readable summary of the kind of problem          |
| `status`   | The HTTP status code, repeated in the body                    |
| `detail`   | Explanation specific to this occurrence                       |
| `instance` | URI of this occurrence, when there is one                     |
| `errors`   | The entries of the error, at least one                        |

Every error carries `errors`, whatever its status: a client reads the cause of any error in
`errors[].code`. Each entry has these members:

| Member    | Content                                                                                 |
| --------- | --------------------------------------------------------------------------------------- |
| `code`    | Machine-readable code of the error, always present                                      |
| `in`      | Location of the input: `body`, `query`, `path` or `header`                              |
| `field`   | Name of the input: dotted path in the body (`items[0].label`), parameter name otherwise |
| `params`  | Values of the constraint that failed, e.g. `{"max": 1000}`                              |
| `message` | Human-readable explanation of this entry                                                |

-   `in` and `field` go together: both are present when the error concerns one input, both are
    absent otherwise. An action forbidden by the resource's own `status` (`409`) or a missing role
    (`403`) concerns no input.
-   `in` tells a body field from a query parameter of the same name. The codes do not depend on the
    location: `UNKNOWN_FIELD` and `REQUIRED_FIELD` also apply to query parameters.
-   `params` is present only when the constraint has values.
-   A read-only field sent in a request is an unknown field: the request schema does not declare it
    (API 3.6), so it answers `UNKNOWN_FIELD`.
-   The per-item failures of a bulk operation (API 4.3) use the same entries.
-   `title`, `detail` and `message` are in English and written for developers. A user interface
    translates the error from `code` and `params`. The API does not read `Accept-Language`.

The codes in the examples below illustrate the format. The reference list is the `ErrorCode`
schema.

Example in the body: a `POST /books` whose body sends the read-only `id`, misses the required
`label` and `authorId`, and contains the misspelled field `genreID` (API 6.3):

```json
{
    "type": "about:blank",
    "title": "Bad Request",
    "status": 400,
    "detail": "The request body has 4 invalid fields.",
    "instance": "/api/rest/books",
    "errors": [
        {
            "code": "UNKNOWN_FIELD",
            "in": "body",
            "field": "id",
            "message": "The field is not declared in the schema."
        },
        {
            "code": "REQUIRED_FIELD",
            "in": "body",
            "field": "label",
            "message": "The field is required."
        },
        {
            "code": "REQUIRED_FIELD",
            "in": "body",
            "field": "authorId",
            "message": "The field is required."
        },
        {
            "code": "UNKNOWN_FIELD",
            "in": "body",
            "field": "genreID",
            "message": "The field is not declared in the schema."
        }
    ]
}
```

Example in the query: `GET /books?authorID=6f1c2b9e-3d4a-4e8b-9a7c-1b2d3e4f5a60&size=5000` (API 5.1, API 5.4):

```json
{
    "type": "about:blank",
    "title": "Bad Request",
    "status": 400,
    "detail": "The request has 2 invalid query parameters.",
    "instance": "/api/rest/books",
    "errors": [
        {
            "code": "UNKNOWN_FIELD",
            "in": "query",
            "field": "authorID",
            "message": "The parameter is not declared in the specification."
        },
        {
            "code": "MAX_VALUE",
            "in": "query",
            "field": "size",
            "params": { "max": 1000 },
            "message": "The value must be at most 1000."
        }
    ]
}
```

Example of a business rule: a `POST /books` whose `authorId` names no author (API 6.1):

```json
{
    "type": "about:blank",
    "title": "Unprocessable Content",
    "status": 422,
    "detail": "The request refers to a resource that does not exist.",
    "instance": "/api/rest/books",
    "errors": [
        {
            "code": "UNKNOWN_REFERENCE",
            "in": "body",
            "field": "authorId",
            "params": { "value": "7d9c8b6a-5e4f-4a3b-9c2d-1e0f9a8b7c6d" },
            "message": "No author has this id."
        }
    ]
}
```

The error responses are shared in `components/responses/*`.

The `code` of an entry is `type: string`. The known values are listed in the `ErrorCode` schema,
an extensible enum (API 9.4): new codes are added without breaking clients.

> **Note.** The errors of this API are written by a `@RestControllerAdvice` restricted to its controllers
> (`basePackages`) with `@Order(HIGHEST_PRECEDENCE)`, so the legacy handler is left unchanged. It
> builds a `ProblemDetail` and sets `errors` with `setProperty`. Each source needs its own mapping:
>
> -   **Body.** `MethodArgumentNotValidException` holds every Bean Validation error. `getField()`
>     gives the dotted path; `unwrap(ConstraintViolation.class)` gives the constraint annotation
>     (`code`) and its attributes (`params`).
> -   **Query.** `HandlerMethodValidationException` holds the `@RequestParam` errors. `field` is the
>     name of the `@RequestParam`, not the name of the Java parameter. The checks of API 5.1 come
>     from the `HandlerInterceptor`, which already works with the public names.
> -   **Business rules.** The services throw an exception of this API that carries the status and the entries.
> -   **`401` and `403`.** Spring Security answers them in its filter chain, before the advice is
>     reached. They require an `AuthenticationEntryPoint` and an `AccessDeniedHandler` on
>     `/api/rest/**` that write the problem with its entry.
> -   **`406` and `5xx`.** Handled by the advice. A `5xx` entry never exposes the exception message.

### (API 6.3) Report every error at once

A response reports all the errors of the request, not only the first one. The client must be able
to fix everything in one round trip.

For example, a body that sends a read-only field, misses two required fields and contains an
unknown field answers one `400 Bad Request` with four entries in `errors`: one per field, each with
its own `code`, `in` and `field` (API 6.2).

> **Note.** Reporting unknown fields together with the validation errors is not the Spring default.
> Spring Boot configures Jackson to ignore unknown fields, and when they are rejected, Jackson stops
> at the first one, before Bean Validation runs. It requires a Jackson
> `DeserializationProblemHandler` that records each unknown field and skips it, active on
> `/api/rest/**` only since the `ObjectMapper` is shared with the legacy API. A validator registered
> through `@InitBinder` then adds the recorded fields to the Bean Validation errors.

Errors that prevent reading the request answer alone, with a single entry in `errors`:

-   a body that is not valid JSON;
-   a body value of the wrong type (`"authorId": 12`, a malformed date);
-   a query parameter value of the wrong type (`?page=abc`).

The value cannot be read, so the other checks cannot run on it.

A response has a single status code, so it can only report errors of the same kind. Errors are
therefore collected within one stage of the request, and the first stage that fails answers:

1. Authentication and authorization (`401 Unauthorized`, `403 Forbidden`): answered alone.
2. Validation of the query and the body (`400 Bad Request`): every error of this stage is reported.
3. Preconditions (`428 Precondition Required`, `412 Precondition Failed`, API 4.10), on an
   existing resource the user may see: otherwise `404 Not Found`.
4. Business rules (`409 Conflict`, `422 Unprocessable Content`): reported once the preconditions pass.

> **Note.** This order is not the Spring default. `@RolesAllowed` is enforced by method security,
> when the controller method is called, so after the body is read and validated: without changes,
> a user without the role sending an invalid body gets a `400` instead of a `403`. Checking the
> authorization first requires a `HandlerInterceptor` on `/api/rest/**` that evaluates the
> `@RolesAllowed` of the target method in `preHandle`, before the arguments are resolved.

## (API 7) Security

### (API 7.1) Authentication

The API accepts one scheme:

| Scheme       | Details                                                                                                   |
| ------------ | --------------------------------------------------------------------------------------------------------- |
| `cookieAuth` | `JSESSIONID` from the existing form login; writes must send `X-CSRF-TOKEN` set to the `CSRF-TOKEN` cookie |

A scheme for machine clients is an open question: the spec declares only what the backend accepts.

### (API 7.2) Access to resources

| Case                                             | Answer                                            |
| ------------------------------------------------ | ------------------------------------------------- |
| The user may not see the resource                | `404 Not Found`, as for an id that does not exist |
| The user sees the resource but may not change it | `403 Forbidden` on the write                      |
| A search or a list                               | Only the resources the user may see               |

A `403` on a read would tell the caller that the id exists. The rule does not depend on how
permissions are granted, so it holds when users get rights over several libraries.

## (API 8) Configuration

The settings the API reads, in `application.yml`:

| Key                           | Default        | Used by          |
| ----------------------------- | -------------- | ---------------- |
| `numahop.time-zone`           | `Europe/Paris` | API 3.2, API 5.6 |
| `numahop.api.bulk-max-items`  | `1000`         | API 4.3          |
| `numahop.api.upload-max-size` | `100MB`        | API 4.4          |

## (API 9) Evolution

The API has no version (API 2.1): a release never breaks a client written for an earlier one.

### (API 9.1) Allowed changes

Allowed in any release:

-   a new endpoint or operation;
-   a new optional query parameter or request field, whose default reproduces the behavior from
    before it existed (API 4.1);
-   a new field in a response;
-   a new value in a response enum, a new error code for a new case.

### (API 9.2) Breaking changes

Never done in place:

-   removing or renaming an endpoint, an operation, a field or a parameter (a rename is a removal);
-   changing the type or the format of a field or a parameter;
-   making an input required, or a validation stricter (a lower maximum, a narrower pattern);
-   changing a default value, the default order of a search, or the limits of `size` (API 5.4);
-   changing the status code or the error code of an existing case;
-   adding a security requirement to an operation;
-   omitting a field that was sent as `null`, or the reverse (API 4.1).

To replace an element, add the new one next to it and deprecate the old one (API 9.7).

### (API 9.3) Not part of the contract

Clients do not depend on:

-   the text of `title`, `detail` and `message`: only `code`, `in`, `field` and `params` count
    (API 6.2);
-   the order of the properties of an object;
-   the format and length of ids (API 3.1);
-   headers the spec does not declare, and response times.

### (API 9.4) Enums

Clients ignore unknown fields in a response and accept unknown enum values. An enum
that appears in a response is declared open, with `x-extensible-enum` instead of `enum`:

```yaml
BookStatus:
    type: string
    x-extensible-enum: [DRAFT, PUBLISHED, OUT_OF_PRINT]
```

An enum used only in requests keeps `enum`: values may be added, never removed.

### (API 9.5) Fields on both sides

A field with the same name in a request and in a response has the same
type, format and limits in both, and a change to it must be allowed in both directions. In the
same way, `authorId` in a request has the type of `author.id` in a response (API 3.3).

### (API 9.6) Newer clients, older servers

Requests stay strict (API 3.6, API 5.1): a client that sends a
field added in a later release to an older instance gets a `400`. Every element added after the
first release carries `x-since` with the release that added it. `GET /info` returns the release of
the instance, so that a client checks it before using a newer element. It is the one route of the
API that answers without authentication: the security configuration lets it through, although
`/api/**` is authenticated (API 2.1). Its response:

```json
{ "release": "26.09" }
```

### (API 9.7) Deprecation

Releases are named `YY.MM`, two a year, in March and September; patch releases do
not count. If that cadence changes, this rule is revisited.

-   A deprecated element carries `deprecated: true`, `x-deprecated-in` with the release that
    deprecated it, and `x-sunset` with the first day of the month of the release 4 releases later:

    ```yaml
    deprecated: true
    x-deprecated-in: '26.09'
    x-sunset: '2028-09-01'
    ```

-   It is removed at the earliest in that release (28.09 in the example), never before.
-   A response to a request that uses it sends `Deprecation` ([RFC 9745][rfc9745]) with the date of
    the deprecating release and `Sunset` ([RFC 8594][rfc8594]) with the `x-sunset` date.

## Open questions

Topics this guide leaves open. Each is settled, and written here, when the first module needs it.

| Topic                     | Open                                                                                                        |
| ------------------------- | ----------------------------------------------------------------------------------------------------------- |
| Long operations           | How the client follows one: the resource that represents it, its statuses, the per-item results, cancelling |
| Machine clients           | An authentication scheme without a session, such as bearer tokens                                           |
| Cross-library permissions | Users who read or change the resources of several libraries                                                 |
| Code generation           | The generator that produces the server interfaces from the spec                                             |

[oas_spec]: https://spec.openapis.org/oas/v3.1.1.html
[rfc6902]: https://www.rfc-editor.org/rfc/rfc6902
[rfc8594]: https://www.rfc-editor.org/rfc/rfc8594
[rfc9745]: https://www.rfc-editor.org/rfc/rfc9745
