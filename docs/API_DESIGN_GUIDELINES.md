# API design guidelines

The OpenAPI specification is located in `src/main/resources/openapi/`.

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

-   `<module>` is the collection name (`doc-units`, `projects`).
-   `<op>` is the operationId without the resource, in kebab-case, with `-by-id` appended when the
    path contains `{id}`:

    | Operation                    | operationId         | File                                     |
    | ---------------------------- | ------------------- | ---------------------------------------- |
    | `GET /doc-units`             | `searchDocUnit`     | `paths/doc-units/search.yaml`            |
    | `POST /doc-units`            | `createDocUnit`     | `paths/doc-units/create.yaml`            |
    | `GET /doc-units/{id}`        | `getDocUnit`        | `paths/doc-units/get-by-id.yaml`         |
    | `PUT /doc-units/{id}`        | `updateDocUnit`     | `paths/doc-units/update-by-id.yaml`      |
    | `PUT /doc-units/{id}/lock`   | `updateDocUnitLock` | `paths/doc-units/update-lock-by-id.yaml` |
    | `POST /doc-units/batch`      | `batchDocUnit`      | `paths/doc-units/batch.yaml`             |
    | `POST /projects/{id}/cancel` | `cancelProject`     | `paths/projects/cancel-by-id.yaml`       |

-   `openapi.yaml` lists every path and points each method to its file. Parameters shared by all the
    operations of a path (`{id}`) are declared there, at the path level.
-   A component goes in the module of the resource it describes (`LibraryReference` in
    `components/libraries/`), even when another module uses it.
-   Every component must be registered in the root `components`.

### (API 1.3) Naming of spec artifacts

| Element                      | Rule                                                                                                                                                                      | Example                                                                                                                                                                                         |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Tags                         | camelCase singular                                                                                                                                                        | `docUnit`, generating `DocUnitApi`                                                                                                                                                              |
| operationId                  | `<op><Resource>[<SubResource>]`, resource singular                                                                                                                        | `searchDocUnit`, `getDocUnit`, `createDocUnit`, `updateDocUnit`, `deleteDocUnit`, `batchDocUnit`, `getDocUnitLock`, `cancelProject`                                                             |
| Request and response schemas | `<Op><Resource>[<SubResource>]<Direction>`. `<Op>` is `Search`, `Get`, `Create`, `Update`, `Delete`, `Batch` or the action name; `<Direction>` is `Request` or `Response` | `SearchDocUnitResponse`, `GetDocUnitResponse`, `CreateDocUnitRequest`, `UpdateDocUnitRequest`, `BatchDocUnitRequest`, `GetDocUnitLockResponse`, `CancelProjectRequest`, `CancelProjectResponse` |
| Resource schemas             | No prefix                                                                                                                                                                 | `DocUnit`, `DocUnitSummary`, `ProjectStatus`                                                                                                                                                    |
| Relation in schemas          | `<Resource>Reference` (API 3.3)                                                                                                                                           | `LibraryReference`, `ProjectReference`                                                                                                                                                          |

A resource schema is never the body of an operation: the body is always a schema named after the
rule above. Resource schemas still exist, and the response bodies are composed from them (API 1.4). For
example, `GetDocUnitResponse` is built `allOf` `DocUnit`.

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

`/api/v2/rest`. The `/api/` prefix keeps the routes behind the existing Spring Security rules
(`/api/**` is authenticated).

Any controller not part of the public api lives under `/api_int`.

### (API 2.2) Collections and items

Collections are kebab-case plural nouns: `/doc-units`, `/bibliographic-records`,
`/multi-lot-deliveries`. An item is `/<collection>/{id}`.

The item of a top-level collection is always `{id}`. The item of a nested child is
`{<child>Id}`, singular camelCase (`/digital-documents/{id}/pages/{pageId}`, API 2.4).

### (API 2.3) One route, one functionality

Each functionality has exactly one route, and each route does exactly one thing.

1. **Reading.** A resource has one canonical URL: its collection and its item (API 2.2), or its
   nested path if it is a child (API 2.4). Resources related to another one are listed by
   filtering their own collection on the relation: `GET /<collection>?<relation>Id=<id>`.
2. **Acting.** The action is carried by the method and the path, never by the query string:
   the CRUD methods on the collection or the item (API 4.1), or a verb action
   `POST /<collection>/{id}/<verb>` (API 4.2). When the action targets one item, its id is in
   the path.
3. **Asking about the state.** The state of a resource (finished, locked, valid…) is a field
   of the resource, read with `GET /<collection>/{id}`.

| Functionality                      | Route                                    | Rule |
| ---------------------------------- | ---------------------------------------- | ---- |
| List the lots of a project         | `GET /lots?projectId=<id>`               | 1    |
| Read a lot                         | `GET /lots/{id}`                         | 1    |
| Cancel a project                   | `POST /projects/{id}/cancel`             | 2    |
| Process an operation               | `POST /operations/{id}/process`          | 2    |
| Check whether an operation is done | field `status` of `GET /operations/{id}` | 3    |

### (API 2.4) Nesting

A path may be nested under an item only in these two cases:

1. **A part of the resource**: it belongs to one resource, has no id of its own,
   and exists at most once per resource. It is either a group of the resource's
   fields read and written together, or a single object attached to the
   resource, such as a lock or a file. Examples: `/doc-units/{id}/lock`,
   `/libraries/{id}/logo`, `/users/{id}/signature`.
2. **A child that only exists through its parent**: digital document pages, per-page checks, import items,
   condition report details and attachments, library parameters. If the child
   also has a top-level `GET /<child>`, it cannot be nested. A nested child has
   no children of its own: a path holds at most two levels of collections. A
   child that needs its own children becomes a top-level collection, filtered by
   its parent (`GET /<child>?<parent>Id=…`). A nested child may still carry parts
   and actions.

Allowed: `/<parent>/{id}/<child>/{childId}`, `/<parent>/{id}/<child>/{childId}/<part>`.

Disallowed: `/<parent>/{id}/<child>/{childId}/<grandchild>[/{grandchildId}]`.

## (API 3) Resource modeling

### (API 3.1) Field naming

| Element                | Rule                                                                                                      | Example                                                                 |
| ---------------------- | --------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| Properties, parameters | camelCase                                                                                                 | `pgcnId`                                                                |
| Primary key            | `id`                                                                                                      |                                                                         |
| Relation, read         | `<name>`, a `<Resource>Reference` (API 3.3)                                                               | `library`, `parent`                                                     |
| Relation, write/filter | `<name>Id`                                                                                                | `libraryId`, `parentId`                                                 |
| Audit fields           | `createdAt`, `lastModifiedAt`, `createdBy`, `lastModifiedBy`                                              |                                                                         |
| Lifecycle              | Field `status`, enum `<Resource>Status`; a resource has either a `status` or an `active` flag, never both | `DocUnitStatus`                                                         |
| Workflow step          | `workflowStep`; enums `WorkflowStepKey`, `WorkflowStepStatus`                                             | The word "state" is not used in identifiers (fields, enums, parameters) |
| Booleans               | Adjective or participle, no `is` prefix; `has<Noun>` for derived existence                                | `active`, `archived`, `hasDigitalDocuments`                             |

### (API 3.2) Dates

Timestamps (audit fields, export dates) are `date-time`. Date-only domain fields (project dates)
and the range filters (API 5.6) are `date`.

Both are written in ISO 8601 form, which is what the OpenAPI formats expect:

| Format      | Shape                                | Example                                                 |
| ----------- | ------------------------------------ | ------------------------------------------------------- |
| `date-time` | `YYYY-MM-DDThh:mm:ss[.fff]` + offset | `2026-09-30T14:05:00Z`, `2026-09-30T16:05:00.250+02:00` |
| `date`      | `YYYY-MM-DD`                         | `2026-09-30`                                            |

A `date-time` always carries its offset (`Z` or `±hh:mm`): `2026-09-30T14:05:00` alone is
invalid. Fractional seconds are optional.

### (API 3.3) Relations

-   **Reference schema.** Each resource that is the target of a relation has a
    `<Resource>Reference` schema: `{id, label}`, nothing else. `label` is the display name of
    the resource, computed by the server.
-   **Read.** In a response, both in `<Resource>` and in `<Resource>Summary`, a relation is a
    field `<name>` of type `<Resource>Reference` (`library`, `project`, `parent`). A reference never
    embeds a summary or a full resource: following a relation never pulls the related
    resource's own relations.
-   **Write and filter.** In a request body and in query parameters, a relation is the
    `<name>Id` field (`libraryId`, `projectId`, `parentId`) (API 3.6, API 5.2). The reference is
    read-only and never appears in a request.
-   A child that only exists through its parent may be nested under it, under the conditions of
    API 2.4.

Simplified example of a "read" resource json object:

```json
{
    "id": "du-42",
    "label": "PGCN-0042 Atlas de la Loire",
    "library": { "id": "lib-1", "label": "BM Angers" },
    "project": { "id": "prj-7", "label": "Cartes anciennes 2026" }
}
```

Simplified example of a write ressource json object:
```json
{
    "id": "du-42",
    "label": "PGCN-0042 Atlas de la Loire",
    "libraryId": "lib-1",
}
```

### (API 3.4) Summaries and full resources

A search returns a page of `<Resource>Summary` (or of `<Resource>`, see 1); `GET /<collection>/{id}`
returns the full `<Resource>`.

1. At most one summary per resource. A resource whose full schema holds nested collections
   always has a summary (see 3).
2. Summary ⊂ full: every field of the summary exists in the full schema with the same name and type.
3. The summary carries the id, the label, the fields shown in list columns and used to sort or
   filter, and the relations as `<Resource>Reference` (API 3.3). Never nested collections.
4. Composition (API 1.4): `<Resource>Summary` is built `allOf` `<Resource>Reference`, and
   `<Resource>` is built `allOf` `<Resource>Summary` (or `<Resource>Reference` when there is no
   summary).
5. No `fields=` or `view=` parameter for now.

### (API 3.5) Page envelope

`content` holds the `<Resource>Summary` items, or the full `<Resource>` items when the resource has
no summary (API 3.4):

```json
{
    "content": [{ "id": "du-42", "label": "PGCN-0042 Atlas de la Loire" }],
    "page": { "number": 0, "size": 20, "totalElements": 134, "totalPages": 7 }
}
```

### (API 3.6) Request bodies

-   **Strict.** An unknown field answers `400 Bad Request` (`errors[].code = UNKNOWN_FIELD`, with `in = body` and `field`, API 6.2).
-   **No read-only fields in requests.** Request schemas do not contain `id`, the audit fields, or
    relations that cannot be written. For example, `UpdateDocUnitRequest` has no `libraryId`, because
    a doc unit cannot change library. Sending such a field is an unknown field.
-   **The path is the identity.** In an operation on an item (`/<collection>/{id}…`), the `{id}` of
    the path is the only id: the request body never carries one. Only operations on a collection,
    such as a batch (API 4.3), carry ids in the body.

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

### (API 4.2) Sub-resources and actions

| Change                                       | Shape                                                         | Returns                                                  |
| -------------------------------------------- | ------------------------------------------------------------- | -------------------------------------------------------- |
| Idempotent, the client chooses the new value | Noun sub-resource: `GET`, `PUT`; `DELETE` if it can be absent | The part (`GET`); no body (`PUT`, `DELETE`)              |
| Cascading effects: other resources change    | Verb action: `POST /<collection>/{id}/<verb>`                 | The updated resource; a `jobId` if the operation is long |

Examples:

-   `PUT /doc-units/{id}/lock`, `DELETE /doc-units/{id}/lock`
-   `POST /projects/{id}/cancel`: it also cancels the workflows of the project's lots
-   `POST /lots/{id}/validate`: it starts the workflow

Create a sub-resource only when a screen edits that part on its own; otherwise the full `PUT`
covers it. A field exposed as a sub-resource is not part of `Update<Resource>Request`: it is
written through its sub-resource only.

`PUT` is reserved for updates without side effects on other resources, on the resource (API 4.1)
or on one of its parts: it stores the values the client sends. The server may only fill the fields
it maintains itself, such as the audit fields or the owner and date of a lock. An update that
changes other resources is a verb action. A state transition is therefore always an action, never
a `PUT` or `PATCH` of `status`: it has effects beyond the resource, and `status` is read-only.

### (API 4.3) Batch

-   Route: `POST /<collection>/batch`, body `Batch<Resource>Request`.
-   One `operation` per request:

    | `operation`                             | Body                                             |
    | --------------------------------------- | ------------------------------------------------ |
    | `create`                                | `items[]` of `Create<Resource>Request`           |
    | `update`                                | `items[]` of `Update<Resource>Request` plus `id` |
    | `delete`                                | `ids[]`                                          |
    | Module-specific action (e.g. unlinking) | Defined when the module is specified             |

-   A batch is always a job: the response carries a `jobId`, and the per-item results are in the job.
-   Before accepting the batch, the server checks the JSON structure and the batch size only. A
    failure answers `400 Bad Request`.
-   The existence of the ids is checked by the job, item by item: an unknown id fails its item
    with a not-found error entry (API 6.2), the per-item equivalent of `404 Not Found`. The other items are still
    processed.
-   The maximum batch size is configurable.

### (API 4.4) Files

A file or another representation is a sub-resource (`GET /lots/{id}/slip`). The format is chosen by
the `Accept` header only (`text/csv`, `application/pdf`…); an unsupported format answers `406 Not Acceptable`. The
format is never in the path (`/csv/{id}`) or in a query parameter.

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

Read-only vocabularies are served as `GET /<vocabulary>`, e.g. `/authorizations`,
`/ocr-languages`. They are not paginated: the response is a bare JSON array, without the page
envelope (API 3.5).

### (API 4.8) Only the operations the domain allows

A module exposes only the operations its domain allows. No operation is declared
just to answer `405 Method Not Allowed`.

For example, digital documents are created by delivery
processing, so `/digital-documents` has no `POST` and no `DELETE`; detaching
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
    { "op": "replace", "path": "/label", "value": "Atlas de la Loire" },
    { "op": "remove", "path": "/description" }
]
```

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
the endpoint does not have. If the server ignored it, `GET /doc-units?projectID=…` (wrong case)
would return the doc units of every project, and the client would not notice. A `400` makes the
mistake visible on the first call.

> **Note.** These checks are not the Spring default. Spring ignores undeclared parameters,
> converts an empty value to `null` (so `?status=` silently means "no filter"), and accepts a repeated
> non-repeatable parameter without error. Rejecting them requires a `HandlerInterceptor` on
> `/api/v2/**` that compares the request parameters with the `@RequestParam` of the target method
> in `preHandle`. Parameters resolved outside `@RequestParam`, such as a `Pageable`, must be
> declared to it explicitly.

### (API 5.2) General parameters

When a module has one of these concepts, it uses this name:

| Concept           | Name                                                                                   | Rule                                                            |
| ----------------- | -------------------------------------------------------------------------------------- | --------------------------------------------------------------- |
| Free text         | `q`                                                                                    | Each module documents the fields searched                       |
| Page              | `page`                                                                                 | API 5.4                                                         |
| Page size         | `size`                                                                                 | API 5.4                                                         |
| Sort              | `sort`                                                                                 | API 5.5                                                         |
| Relation          | `libraryId`, `projectId`, `lotId`, `trainId`, `deliveryId`, `providerId`, `docUnitId`… | Filter name = property name                                     |
| Known ids         | `id`                                                                                   | Repeatable                                                      |
| Lifecycle         | `status`                                                                               | Enum of the resource (API 3.1)                                  |
| Active            | `active`                                                                               | API 5.7                                                         |
| Audit dates       | `createdAtFrom`, `createdAtTo`, `lastModifiedAtFrom`, `lastModifiedAtTo`               | API 5.6                                                         |
| Other date ranges | `<field>From`, `<field>To`                                                             | Named after the real field: `receptionDateFrom`, `returnDateTo` |

Module-specific parameters follow the same naming rules.

### (API 5.3) Multi-valued parameters

A filter is repeatable only where a screen needs a multi-select. Arrays are serialized with
`style: form`, `explode: true`, stated explicitly: `?libraryId=a&libraryId=b`.

### (API 5.4) Pagination

`page` is zero-based, default 0. `size` goes from 1 to 1000, default 20.

### (API 5.5) Sort

`sort=-createdAt,label`: comma-separated keys, applied in order; `-` before a
key sorts it descending. The keys are public property names, listed per
endpoint; the server maps them to the persistence paths. An unknown key answers
`400 Bad Request`. A relation key is the name of the relation (`library`) and sorts by
the `label` of its reference (API 3.3).

### (API 5.6) Date ranges

A range is a `<field>From` / `<field>To` pair of type `date`. Both bounds are
inclusive: `To` includes the whole day. A bare `from` / `to` is not allowed: a
range is always named after its field.

Days are those of the server time zone. On a `date-time` field, `createdAtFrom=2026-09-30` starts
at midnight server time and `createdAtTo=2026-09-30` ends at the last instant of that day.

### (API 5.7) Booleans

Absent means no filter; `true` and `false` filter strictly. Boolean filters have
no default.

## (API 6) Status codes and errors

### (API 6.1) Status codes

| Case                                                           | Code                                         |
| -------------------------------------------------------------- | -------------------------------------------- |
| Create                                                         | `201 Created` + `Location`, no body          |
| Get, sub-resource read, action                                 | `200 OK`                                     |
| Update, sub-resource write                                     | `204 No Content`                             |
| Delete                                                         | `204 No Content`                             |
| Unknown id, absent sub-resource                                | `404 Not Found`                              |
| Delete of a resource in use                                    | `409 Conflict`                               |
| Action not allowed by the resource's own `status`              | `409 Conflict`                               |
| Action whose condition on other resources or on the body fails | `422 Unprocessable Content`                  |
| Invalid request (query or body)                                | `400 Bad Request`                            |
| Not logged in / not allowed                                    | `401 Unauthorized` / `403 Forbidden`         |
| Long operation or batch accepted                               | `202 Accepted`, the body carries the `jobId` |
| Unsupported `Accept`                                           | `406 Not Acceptable`                         |

For example, cancelling a project that is already closed answers `409`: its own `status` forbids
it. Validating a lot that holds no doc unit answers `422`: the lot's status allows it, but a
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
-   The per-item failures of a batch job (API 4.3) use the same entries.

The codes in the examples below illustrate the format. The reference list is the `ErrorCode`
schema.

Example in the body: a `POST /doc-units` whose body sends the read-only `id`, misses the required
`label` and `libraryId`, and contains the misspelled field `projectID` (API 6.3):

```json
{
    "type": "about:blank",
    "title": "Bad Request",
    "status": 400,
    "detail": "The request body has 4 invalid fields.",
    "instance": "/api/v2/rest/doc-units",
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
            "field": "libraryId",
            "message": "The field is required."
        },
        {
            "code": "UNKNOWN_FIELD",
            "in": "body",
            "field": "projectID",
            "message": "The field is not declared in the schema."
        }
    ]
}
```

Example in the query: `GET /doc-units?projectID=prj-7&size=5000` (API 5.1, API 5.4):

```json
{
    "type": "about:blank",
    "title": "Bad Request",
    "status": 400,
    "detail": "The request has 2 invalid query parameters.",
    "instance": "/api/v2/rest/doc-units",
    "errors": [
        {
            "code": "UNKNOWN_FIELD",
            "in": "query",
            "field": "projectID",
            "message": "The parameter is not declared in the specification."
        },
        {
            "code": "MAX_QUERY_SIZE",
            "in": "query",
            "field": "size",
            "params": { "max": 10000 },
            "message": "The value must be at most 1000."
        }
    ]
}
```

Example of a business rule: a `POST /doc-units` whose `libraryId` names no library (API 6.1):

```json
{
    "type": "about:blank",
    "title": "Unprocessable Content",
    "status": 422,
    "detail": "The request refers to a resource that does not exist.",
    "instance": "/api/v2/rest/doc-units",
    "errors": [
        {
            "code": "UNKNOWN_REFERENCE",
            "in": "body",
            "field": "libraryId",
            "params": { "value": "lib-99" },
            "message": "No library has this id."
        }
    ]
}
```

The error responses are shared in `components/responses/*`.

`ValidationError.code` is `type: string`. The known values are listed in the `ErrorCode` schema,
for documentation only: adding a code must not break clients that deserialize enums strictly.

> **Note.** The v2 errors are written by a `@RestControllerAdvice` restricted to the v2 controllers
> (`basePackages`) with `@Order(HIGHEST_PRECEDENCE)`, so the legacy handler is left unchanged. It
> builds a `ProblemDetail` and sets `errors` with `setProperty`. Each source needs its own mapping:
>
> -   **Body.** `MethodArgumentNotValidException` holds every Bean Validation error. `getField()`
>     gives the dotted path; `unwrap(ConstraintViolation.class)` gives the constraint annotation
>     (`code`) and its attributes (`params`).
> -   **Query.** `HandlerMethodValidationException` holds the `@RequestParam` errors. `field` is the
>     name of the `@RequestParam`, not the name of the Java parameter. The checks of API 5.1 come
>     from the `HandlerInterceptor`, which already works with the public names.
> -   **Business rules.** The services throw a v2 exception that carries the status and the entries.
> -   **`401` and `403`.** Spring Security answers them in its filter chain, before the advice is
>     reached. They require an `AuthenticationEntryPoint` and an `AccessDeniedHandler` on
>     `/api/v2/**` that write the problem with its entry.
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
> `/api/v2/**` only since the `ObjectMapper` is shared with the legacy API. A validator registered
> through `@InitBinder` then adds the recorded fields to the Bean Validation errors.

Errors that prevent reading the request answer alone, with a single entry in `errors`:

-   a body that is not valid JSON;
-   a body value of the wrong type (`"libraryId": 12`, a malformed date);
-   a query parameter value of the wrong type (`?page=abc`).

The value cannot be read, so the other checks cannot run on it.

A response has a single status code, so it can only report errors of the same kind. Errors are
therefore collected within one stage of the request, and the first stage that fails answers:

1. Authentication and authorization (`401 Unauthorized`, `403 Forbidden`): answered alone.
2. Validation of the query and the body (`400 Bad Request`): every error of this stage is reported.
3. Business rules (`404 Not Found`, `409 Conflict`, `422 Unprocessable Content`): reported once validation passes.

> **Note.** This order is not the Spring default. `@RolesAllowed` is enforced by method security,
> when the controller method is called, so after the body is read and validated: without changes,
> a user without the role sending an invalid body gets a `400` instead of a `403`. Checking the
> authorization first requires a `HandlerInterceptor` on `/api/v2/**` that evaluates the
> `@RolesAllowed` of the target method in `preHandle`, before the arguments are resolved.

## (API 7) Security

Either scheme is accepted:

| Scheme       | Clients         | Details                                                                                                   |
| ------------ | --------------- | --------------------------------------------------------------------------------------------------------- |
| `cookieAuth` | Browsers        | `JSESSIONID` from the existing form login; writes must send `X-CSRF-TOKEN` set to the `CSRF-TOKEN` cookie |
| `bearerAuth` | Machine clients | `Authorization: Bearer <token>`, no CSRF token. **Not implemented in the backend yet**                    |

[oas_spec]: https://spec.openapis.org/oas/v3.1.1.html
[rfc6902]: https://www.rfc-editor.org/rfc/rfc6902
