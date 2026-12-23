# JSON:API

API Platform supports the [JSON:API](https://jsonapi.org) format. When a client sends a request with
an `Accept: application/vnd.api+json` header, API Platform serializes responses following the
JSON:API specification.

For details on enabling formats, see [content negotiation](content-negotiation.md).

## Entity Identifiers as Resource IDs

Since API Platform 5.0, entity identifiers are used as the `id` field of JSON:API resource objects
by default (`use_iri_as_id` defaults to `false`). If you are upgrading from an earlier version and
relied on the previous default (the IRI as the JSON:API `id`), see the
[upgrade guide](upgrade-guide.md) for the migration path.

```yaml
# config/packages/api_platform.yaml
api_platform:
    jsonapi:
        use_iri_as_id: false # the default since API Platform 5.0
```

With this configuration, the JSON:API `id` field contains the entity identifier (e.g., `"10"`)
instead of the full IRI (e.g., `"/dummies/10"`). A `links.self` field is added to each resource
object for navigation:

```json
{
    "data": {
        "id": "10",
        "type": "Dummy",
        "links": {
            "self": "/dummies/10"
        },
        "attributes": {
            "name": "Dummy #10"
        },
        "relationships": {
            "relatedDummy": {
                "data": {
                    "id": "1",
                    "type": "RelatedDummy"
                }
            }
        }
    }
}
```

Relationships reference related resources by entity identifier and `type`.

### Composite Identifiers

Resources with composite identifiers use a semicolon-separated string as the `id` value (e.g.,
`"field1=val1;field2=val2"`).

### Writing IRIs as Identifiers

With `use_iri_as_id` set to `false`, a client must send plain identifiers as `data.id` and as
relationship ids on `POST`, `PUT` and `PATCH` requests. An IRI such as `"/authors/1"` is rejected
with a `400` response. Since 5.1, the `write_id_as_iris` option accepts IRIs too, and plain
identifiers keep working. It is meant to ease the migration of clients that still send IRIs.

**Symfony**:

```yaml
# config/packages/api_platform.yaml
api_platform:
    jsonapi:
        use_iri_as_id: false
        write_id_as_iris: true # default: false
```

**Laravel**:

```php
// config/api-platform.php
return [
    'jsonapi' => [
        'use_iri_as_id' => false,
        'write_id_as_iris' => true, // default: false
    ],
];
```

A string starting with `/` is read as an IRI. The option only changes how requests are read: the
serialized `id` stays the plain identifier, and it has no effect when `use_iri_as_id` is `true`.

### Resources Without a Standalone Item Endpoint

API Platform must resolve the IRI for any resource that appears in a relationship. If a resource has
no standalone `GET` item endpoint (for example, it is only exposed as a subresource), IRI resolution
fails.

Use the `NotExposed` operation to register a URI template for internal IRI resolution without
exposing a public endpoint. A `NotExposed` operation registers the route internally but returns a
`404` response when accessed directly:

```php
<?php

namespace App\Entity;

use ApiPlatform\Metadata\NotExposed;

#[NotExposed(uriTemplate: '/tags/{id}')]
class Tag
{
    public int $id;
    public string $label;
}
```

This allows a parent resource to reference `Tag` objects in its relationships while `Tag` itself has
no public item endpoint. The `NotExposed` operation requires a `uriTemplate` with a single URI
variable.

## Client-Generated IDs

The
[JSON:API specification allows clients to supply their own `id` on `POST`](https://jsonapi.org/format/#crud-creating-client-ids)
when the server agrees to accept it. This is useful when the client generates a UUID before sending
the request and needs the server to persist it as-is.

By default, API Platform rejects client-supplied `data.id` on `POST` with a `400` response. Enable
it explicitly when needed.

### Enabling Globally

**Symfony:**

```yaml
# config/packages/api_platform.yaml
api_platform:
    jsonapi:
        allow_client_generated_id: true
```

**Laravel** (`config/api-platform.php`):

```php
'jsonapi' => [
    'allow_client_generated_id' => true,
],
```

### Enabling Per Operation

Use the `denormalizationContext` on the `#[Post]` operation to enable the feature for a single
endpoint without affecting the rest of the API:

```php
<?php

namespace App\ApiResource;

use ApiPlatform\JsonApi\Serializer\ItemNormalizer;
use ApiPlatform\Metadata\ApiResource;
use ApiPlatform\Metadata\Get;
use ApiPlatform\Metadata\Post;

#[ApiResource(
    formats: ['jsonapi' => ['application/vnd.api+json']],
    operations: [
        new Get(uriTemplate: '/books/{id}'),
        new Post(
            uriTemplate: '/books',
            denormalizationContext: [ItemNormalizer::ALLOW_CLIENT_GENERATED_ID => true],
        ),
    ],
)]
class Book
{
    public ?string $id = null;
    public string $title = '';
}
```

A request that supplies `data.id` is then accepted:

```http
POST /api/books HTTP/1.1
Accept: application/vnd.api+json
Content-Type: application/vnd.api+json

{
    "data": {
        "type": "Book",
        "id": "01932b4c-a3f1-7b7e-9e5b-3d8f1c2e4a6d",
        "attributes": {
            "title": "Hyperion"
        }
    }
}
```

The supplied `id` is passed to the entity's `id` setter. The processor is responsible for persisting
it. The response output schema still requires `id`; only the `POST` input schema marks it as
optional.

## Strict Resource Type Checking

Since API Platform 5.1, the `strict_resource_type` option makes API Platform enforce the `type`
member of the resource object in write requests. It is disabled by default, so existing clients keep
working.

When enabled:

- a resource object without a string `type` member is rejected with a `400 Bad Request`;
- on `POST`, `PUT` and `PATCH`, a `type` that does not match the endpoint is rejected with a
  `409 Conflict`, as the
  [specification requires](https://jsonapi.org/format/#crud-creating-responses-409). The accepted
  types are the short name of the operation and the type the serializer emits for the class. The
  latter matters for a class declared as several resources, as the serializer always emits the type
  of the first one.

The `409` response is raised through `ApiPlatform\Metadata\Exception\ConflictException`, which both
the Symfony and Laravel error handlers map to the `409` status.

### Enabling Strict Types Globally

**Symfony:**

```yaml
# config/packages/api_platform.yaml
api_platform:
    jsonapi:
        strict_resource_type: true
```

**Laravel** (`config/api-platform.php`):

```php
'jsonapi' => [
    'strict_resource_type' => true,
],
```

### Enabling Strict Types Per Operation

Set the `strict_resource_type` key of the `denormalizationContext` to enable the check on a single
operation:

```php
<?php

namespace App\ApiResource;

use ApiPlatform\JsonApi\Serializer\ItemNormalizer;
use ApiPlatform\Metadata\ApiResource;
use ApiPlatform\Metadata\Post;

#[ApiResource(
    formats: ['jsonapi' => ['application/vnd.api+json']],
    operations: [
        new Post(
            uriTemplate: '/books',
            denormalizationContext: [ItemNormalizer::STRICT_RESOURCE_TYPE => true],
        ),
    ],
)]
class Book
{
    public ?string $id = null;
    public string $title = '';
}
```

With this configuration, the following request is rejected with a `409 Conflict`, because `Author`
is not the type of the `/books` endpoint:

```http
POST /api/books HTTP/1.1
Accept: application/vnd.api+json
Content-Type: application/vnd.api+json

{
    "data": {
        "type": "Author",
        "attributes": {
            "title": "Hyperion"
        }
    }
}
```

## Resource Identifier Conflicts

Since API Platform 5.1, a `PATCH` or `PUT` request whose `data.id` does not match the identifier of
the endpoint is rejected with a `409 Conflict`, as the
[specification requires](https://jsonapi.org/format/#crud-updating-responses-409). Previously, the
request was applied to the resource of the endpoint and the `data.id` was ignored. No configuration
is needed.

With `strict_resource_type` enabled, a mismatched `data.type` is also rejected with a `409` on
`PATCH` and `PUT`.

## Strict Member Names

A resource with `id`, `type`, `links`, `relationships` or `included` properties collides with the
members of a JSON:API resource object. By default, API Platform renames these properties by
prefixing them with an underscore (`_id`, `_type`, `_links`, `_relationships` and `_included`).
Member names starting with an underscore are not valid according to the
[specification](https://jsonapi.org/format/#document-member-names).

Since API Platform 5.1, the opt-in `strict_member_names` option exposes the `id` and `type`
properties as the `resourceId` and `resourceType` attributes. The `links`, `relationships` and
`included` properties are no longer renamed. The option also applies to the generated JSON Schema
and OpenAPI documentation.

**Symfony:**

```yaml
# config/packages/api_platform.yaml
api_platform:
    jsonapi:
        strict_member_names: true
```

**Laravel** (`config/api-platform.php`):

```php
'jsonapi' => [
    'strict_member_names' => true,
],
```

With this option, a `Book` resource exposing a `type` property is serialized as:

```json
{
    "data": {
        "id": "1",
        "type": "Book",
        "attributes": {
            "resourceType": "novel"
        }
    }
}
```

> [!WARNING] Enabling the option changes the names clients send and receive for these properties.

## Blank Nodes

A [blank node](serialization.md#blank-node-relations) is an object without identity, so it cannot
become a resource identifier. A relation to it is inlined under `attributes`. It is not in
`relationships` nor in `included`. The example is abbreviated:

```json
{
    "data": {
        "id": "/furniture_showrooms/1",
        "type": "FurnitureShowroom",
        "attributes": {
            "_id": 1,
            "chair": { "owner": "alice" },
            "chairs": [{ "owner": "bob" }, { "owner": "carol" }]
        }
    }
}
```
