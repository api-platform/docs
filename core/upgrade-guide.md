# Upgrade Guide

## API Platform 5.0 to 5.1

5.1 deprecates some APIs, they keep working until they are removed in 6.0, adds opt-in experimental
features such as the [JSON Schema generator](#json-schema-generator-experimental) and named
resources, and changes how `input` and `output` classes are handled, see
[breaking changes](#api-platform-51-breaking-changes).

### API Platform 5.1 Breaking Changes

The [input and output classes are resources](dto.md#why-input-and-output-classes-are-resources)
since 5.1. This is the result of the
[RFC "an operation's output is its own resource"](https://github.com/api-platform/core/issues/8849)
and it changes the following behaviors.

#### Blank Node Relations Are Embedded

A resource without item operation and without identifier is a blank node. A relation to a blank node
was serialized as a `/.well-known/genid/...` IRI that changes on every request, so its data never
reached the client. It is now embedded, without id, in every format: no `@id` in JSON-LD and JSON,
`_embedded` only in HAL, inlined under `attributes` in JSON:API. To opt out, set per property an
explicit `genId: true`, `readableLink: false` (not honored by HAL) or `writableLink: false`.

- A nested document is accepted by default when denormalizing a blank node relation. An IRI, or an
  embedded object with an `@id`, gets the generic 400 error.
- In JSON Schema and OpenAPI, the definitions under a blank node get a `_noid` suffix and are
  referenced with `$ref` instead of `iri-reference`. JSON:API `included` does not list blank nodes
  anymore.
- A property typed as a subclass of a blank node resource, which is not a resource itself, is a
  blank node too. It was a 500 error in HAL and JSON:API.
- The JSON Schema generator (`JSON_SCHEMA_GENERATOR`) honors an operation-level `gen_id: false` on
  nested definitions.

#### Input and Output Classes Are Collected as Resources

The classes declared as `input` or `output` are collected with the resource names. As a result:

- the JSON-LD `@context` of an output is `/contexts/{ShortName}` instead of an inline context, and
  `/docs.jsonld` lists the collected DTOs as `hydra:supportedClass`,
- `isResourceClass()` and `getResourceClass()` are `true` for the collected classes,
- the cache keys changed (`resource_name_collection_v2`, `resource_metadata_collection_v2_`, Laravel
  included): clear your metadata cache when you upgrade,
- an abstract class declared as `input` or `output` without a serializer `#[DiscriminatorMap]` is
  deprecated, it is not collected and will throw in 6.0.

Two classes sharing a short name are collected as `<ShortName>2` with a logged warning: set a
distinct `name` on the declaration to choose it, as described in
[naming collected classes](dto.md#if-two-output-classes-share-a-short-name).

#### A View Has the Type of Its Resource

An operation with an `output` and an `itemUriTemplate` or a `canonicalUriTemplate` resolving to an
operation is a [view](dto.md#return-a-smaller-shape-of-a-resource): its output has the `@id` and the
`@type` (`type` in JSON:API) of that resource.

- A `canonicalUriTemplate` set on the resource does not cascade anymore onto an operation whose
  output differs from the resource. Declare the template on the operation to make it a view.
- An item template that does not resolve to an operation does not make the docs treat the output as
  a view anymore.

#### Mapped Writes Return the Output Class

With the Object Mapper, a write operation maps the persisted entity to the `output` class and
responds with it, instead of the resource class.

- `Location` and `Content-Location` are the IRI of the resource the operation acted on. There is no
  header anymore when nothing identifies the resource, it used to be the IRI of the collection.
- On a mapped write that is not a view, `Location` is the IRI of the entity while the body is a
  blank node output.
- Declaring a second `#[ApiResource]` that shares the entity through `stateOptions` to change the
  shape of a write response is no longer needed. It published one thing under two types. Use a
  [view](dto.md#return-a-smaller-shape-of-a-resource) instead.

#### Collected Outputs Are Normalized in a Single Pass

A collected output is normalized by the item normalizer of the format in one pass, instead of going
through the serializer a second time with a rewritten context. A normalizer that was selected
through the second pass (`api_platform_output` context) is no longer reached for collected outputs:
decorate the item normalizer of the format instead. The outputs that are not collected keep the
previous path.

The `ObjectNormalizer` extra constructor arguments of the HAL, JSON:API and GraphQL serializers, and
the `GraphQl\Serializer\ObjectNormalizer::ITEM_*` constants are deprecated.

#### Doctrine Eager Loading Follows the Serialized Shape

For a resource mapped with the Object Mapper or read through `stateOptions`, the ORM eager loading
joins the relations of the serialized shape, see
[eager loading](dto.md#eager-loading-follows-the-serialized-shape). These resources get joins they
did not get before, so `max_joins` may be reached sooner, and `fetch_partial` does not narrow the
joined relations.

#### JSON:API Error Objects Have No `type` Member

JSON:API error objects no longer have a top-level `type` member, it is not part of the
specification. The value moved to `links.type`: read `links.type` instead of `type`. The `id` member
is unchanged.

```diff
 {
     "errors": [
         {
-            "type": "/errors/422",
+            "links": {"type": "/errors/422"},
             "status": "422"
         }
     ]
 }
```

#### JSON:API Conflicts Return 409

A `PATCH` or `PUT` request whose `data.id` does not match the identifier of the endpoint now returns
a `409 Conflict`. Previously the request was applied to the resource of the endpoint and `data.id`
was ignored. With the `jsonapi.strict_resource_type` option enabled, a `data.type` that does not
match the endpoint also returns a `409` on `PATCH` and `PUT`. The opt-in
`jsonapi.strict_member_names` option exposes the `id` and `type` properties as `resourceId` and
`resourceType` attributes. See [JSON:API](jsonapi.md#resource-identifier-conflicts).

#### Laravel JSON:API Writes Follow `use_iri_as_id`

On Laravel, the JSON:API denormalizer ignored `jsonapi.use_iri_as_id` and always expected IRIs in
`data.id` and in relationship ids on writes, while reads returned plain identifiers. Writes now
follow the setting. With the default `use_iri_as_id: false`, a request that sends
`"id": "/api/authors/1"` as a relationship id returns a `400`: send `"id": "1"` instead.

To keep accepting IRIs while clients migrate, enable `jsonapi.write_id_as_iris` (Symfony and
Laravel, `false` by default). Plain identifiers are accepted as well, and the output is unchanged.
See [JSON:API](jsonapi.md#writing-iris-as-identifiers).

```php
// config/api-platform.php
return [
    'jsonapi' => [
        'use_iri_as_id' => false,
        'write_id_as_iris' => true,
    ],
];
```

#### `ForeignKeyConstraintViolationException` Maps to 409 by Default

`Doctrine\DBAL\Exception\ForeignKeyConstraintViolationException` is added to the Symfony bundle's
default `exception_to_status` map, resolving to `409 Conflict`. Deleting a row that other rows still
reference, or writing a reference to a row that does not exist, previously fell through to `500`.

To restore the previous status, map the exception to `500`. The `exception_to_status` configuration
is not merged with the defaults, so keep the default lines:

```yaml
# api/config/packages/api_platform.yaml
api_platform:
    exception_to_status:
        Symfony\Component\Serializer\Exception\ExceptionInterface: 400
        ApiPlatform\Metadata\Exception\InvalidArgumentException: 400
        Doctrine\ORM\OptimisticLockException: 409
        Doctrine\DBAL\Exception\UniqueConstraintViolationException: 422
        Doctrine\DBAL\Exception\ForeignKeyConstraintViolationException: 500
```

See [Exception to status](errors.md#exception-to-status).

#### `DateFilter` Values Are Validated

When parameter validation is enabled, the `DateFilter` of Doctrine ORM, Doctrine ODM and Laravel
returns a `422 Unprocessable Entity` for an unknown operator, a missing operator, an array value, or
a `null` or empty value. For example, `?createdAt=null` and `?createdAt=` returned the whole
collection before.

The filter schema is now a closed object whose properties are `after`, `before`, `strictly_after`
and `strictly_before`. The OpenAPI parameters of each operator, such as `createdAt[after]`, are
scalars.

#### GraphQL Scalar Lists Are Typed

GraphQL properties typed as a list of `bool`, `int`, `float` or `string` are now exposed as
`[Boolean]`, `[Int]`, `[Float]` and `[String]` instead of the `Iterable` scalar. Dictionaries and
lists of other types still use `Iterable`. Update the schemas and the clients that query these
fields.

#### JSON Schema Describes PHPDoc Array Shapes

A property typed with a PHPDoc `array{...}` shape, such as `array{name: string, age?: int}`, is
documented as an object with `properties` and `required`, instead of a generic object or array. The
generated schemas change for these properties.

#### ReDoc 3

The ReDoc page uses Redoc 3, which ships its script as an ES module without the `Redoc` global:

- Laravel applications must republish the assets, otherwise the page is blank:
  `php artisan vendor:publish --tag=api-platform-assets --force`.
- Assets served from another origin need CORS headers, as the browser fetches module scripts in CORS
  mode.
- A copied template or a custom script that uses the `Redoc` global must be updated: the template
  loads `redoc.standalone.js` with `<script type="module" id="redoc-standalone">`, and
  `init-redoc-ui.js` imports `init` from that script's URL.

### API Platform 5.1 Deprecations

#### Immutable Parameters

Parameters live in operation metadata that is cached and shared across requests, so mutating them
leaked values from one request to the next in long-running workers. `Parameter` and `Parameters` are
now immutable.

`Parameter::setValue()` is deprecated. A parameter provider returns the resolved value instead of
mutating the parameter it receives. `ParameterProviderInterface::provide()` now returns
`Operation|Parameter|null`: return `$parameter->withValue($value)` to change only the value, or an
`Operation` holding the replaced parameter. Callable providers, including those of
`ResponseHeaderParameter`, follow the same contract. Existing implementations returning `?Operation`
stay valid.

```diff
-public static function decodeName(Parameter $parameter, array $parameters = [], array $context = []): void
+public static function decodeName(Parameter $parameter, array $parameters = [], array $context = []): Parameter
 {
-    $parameter->setValue(base64_decode((string) $parameter->getValue(), true));
+    return $parameter->withValue(base64_decode((string) $parameter->getValue(), true));
 }
```

`Parameters::add()`, `remove()` and `sort()` are deprecated in favor of `with()`, `without()` and
`sorted()`, which return a new instance. In a custom metadata factory:

```diff
-$parameters->add('key', $parameter);
+$parameters = $parameters->with('key', $parameter);
 $operation = $operation->withParameters($parameters);
```

#### The `compositeIdentifier` Argument of `ApiResource`

The `compositeIdentifier` argument of `ApiResource` has no effect and is deprecated. Set
`compositeIdentifier` on a `Link` instead.

```diff
-#[ApiResource(compositeIdentifier: false)]
+#[ApiResource(uriVariables: ['id' => new Link(compositeIdentifier: false)])]
```

#### The `queryParameterValidate` Option

The `queryParameterValidate` operation option of the YAML resource configuration has no effect and
is deprecated. Use `queryParameterValidationEnabled` instead.

### JSON Schema Generator (Experimental)

> [!WARNING] This feature is experimental and opt-in. It can change in a minor release. It is
> implemented in [api-platform/core#8683](https://github.com/api-platform/core/pull/8683) (see the
> [changed files](https://github.com/api-platform/core/pull/8683/files)). The legacy factory chain
> stays the default and is not removed in 5.1.

API Platform 5.1 can build JSON Schemas with the
[`symfony/json-schema`](https://github.com/symfony/json-schema) component instead of
`ApiPlatform\JsonSchema\SchemaFactory`. The generated schemas are meant to match the legacy ones:
the same functional test goldens run against both implementations
([`GoldenSchemaTest`](https://github.com/api-platform/core/blob/main/tests/Functional/JsonSchema/GoldenSchemaTest.php)).

#### Enable the Generator

Install the component, which requires PHP 8.2 or later and `symfony/json-schema` `^8.2`, and set the
flag:

```console
composer require symfony/json-schema
```

```yaml
# api/config/packages/api_platform.yaml
api_platform:
    json_schema:
        generator: true # defaults to false
```

The option is defined in
[`Configuration.php`](https://github.com/api-platform/core/blob/main/src/Symfony/Bundle/DependencyInjection/Configuration.php).
If `symfony/json-schema` is missing, the container throws a `LogicException` at compile time
([`ApiPlatformExtension.php`](https://github.com/api-platform/core/blob/main/src/Symfony/Bundle/DependencyInjection/ApiPlatformExtension.php)).

The generator is available with the Symfony integration only. The Laravel service provider
(`ApiPlatform\Laravel\ApiPlatformProvider`) has no such option and keeps registering the legacy
`SchemaFactory`, `DefinitionNameFactory` and `SchemaPropertyMetadataFactory`.

#### What Keeps Working

When the flag is on,
[`json_schema_generator.php`](https://github.com/api-platform/core/blob/main/src/Symfony/Bundle/Resources/config/json_schema_generator.php)
redefines the `api_platform.json_schema.schema_factory` service with
[`ApiPlatform\JsonSchema\Generator\GeneratorSchemaFactory`](https://github.com/api-platform/core/blob/main/src/JsonSchema/Generator/GeneratorSchemaFactory.php),
which implements `ApiPlatform\JsonSchema\SchemaFactoryInterface`. Everything that targets the
service id or the interface keeps working:

- The `ApiPlatform\JsonSchema\SchemaFactoryInterface` alias still points to
  `api_platform.json_schema.schema_factory`
  ([`json_schema.php`](https://github.com/api-platform/core/blob/main/src/Symfony/Bundle/Resources/config/json_schema.php)).
- The format wrappers still decorate `api_platform.json_schema.schema_factory`: Hydra, JSON:API and
  HAL at priority `0`, `ApiPlatform\JsonSchema\BackwardCompatibleSchemaFactory` at priority `-2`.
  Your own decorators of that id keep applying on top of the generator.
- The `api:json-schema:generate` command, the OpenAPI factory and the MCP schema factory use the
  same service id.
- `#[ApiProperty(schema: [...])]`, `jsonSchemaContext` and `openapiContext` are still honored. The
  `ApiPlatform\JsonSchema\Metadata\Property\Factory\SchemaPropertyMetadataFactory` decoration of
  `api_platform.metadata.property.metadata_factory` stays registered, and the generator reads its
  result.
- The `openapi_definition_name` serializer context key still sets the definition name.

#### What No Longer Applies

The following legacy classes are not used by the generator. Decorating or replacing them has no
effect on the core schema factory.

- `ApiPlatform\JsonSchema\SchemaFactory` (final) is not instantiated anymore. Depend on
  `SchemaFactoryInterface`. The generator does not implement `SchemaFactoryAwareInterface`.
- `api_platform.json_schema.definition_name_factory` (`DefinitionNameFactory`,
  `DefinitionNameFactoryInterface`) is replaced by
  [`ApiPlatform\JsonSchema\Generator\ApiPlatformDefinitionPolicy`](https://github.com/api-platform/core/blob/main/src/JsonSchema/Generator/ApiPlatformDefinitionPolicy.php),
  service `api_platform.json_schema.generator.definition_policy`, an implementation of
  `Symfony\Component\JsonSchema\DefinitionPolicy\DefinitionPolicyInterface`.
- The property schema logic of `SchemaFactory` is replaced by
  [`ApiPropertySchemaProvider`](https://github.com/api-platform/core/blob/main/src/JsonSchema/Generator/ApiPropertySchemaProvider.php)
  (`PropertySchemaProviderInterface`) and
  [`ApiPropertySchemaEnricher`](https://github.com/api-platform/core/blob/main/src/JsonSchema/Generator/ApiPropertySchemaEnricher.php)
  (`PropertySchemaEnricherInterface`), both in `ApiPlatform\JsonSchema\Generator`.

The definition name factory is still passed to the Hydra, JSON:API and HAL wrappers (`hydra.php`,
`jsonapi.php`, `hal.php`), so a decorator of `api_platform.json_schema.definition_name_factory` only
affects the names those wrappers compute themselves. To change how definitions are named, decorate
`api_platform.json_schema.generator.definition_policy`. `ApiPlatformDefinitionPolicy` is `final`, so
decorate the service and implement `DefinitionPolicyInterface::nameFor()`:

```php
public function nameFor(
    ObjectType|GenericType $type,
    Configuration $config,
    SchemaDocument $document,
    ?DefinitionParent $parent = null,
): string;
```

The name is the identity of a definition: anything that changes its shape (groups, attributes,
format) must be part of it, otherwise the generator throws when two shapes share a name. The
`ApiPlatformDefinitionPolicy` methods used by the built-in processors (`isPartial()`,
`resolveGenId()`, `findNestedOperation()`) are not part of the interface; a decorating policy has to
keep them if you inject the decorated service into the built-in processors.

If you decorated `SchemaPropertyMetadataFactory` itself, move the change to a regular
`PropertyMetadataFactoryInterface` decorator, or to a custom
`Symfony\Component\JsonSchema\PropertySchemaEnricher\PropertySchemaEnricherInterface`
(`enrich(PropertySchema $property, Configuration $config, SchemaDocument $document): PropertySchema`)
or `Symfony\Component\JsonSchema\PropertySchemaProvider\PropertySchemaProviderInterface`
(`provide(string $class, string $property, Configuration $config, SchemaDocument $document): ?array`).
Both interfaces come from `symfony/json-schema`. `GeneratorSchemaFactory` instantiates its own
provider and enricher in its constructor and does not collect tagged ones, so custom providers and
enrichers need a decorated `api_platform.json_schema.schema_factory` or a different approach: the
supported extension point in 5.1 is the definition processor described below.

#### Customize Definitions

A definition processor post-processes every object definition once its properties are built. It
implements `Symfony\Component\JsonSchema\DefinitionProcessor\DefinitionProcessorInterface`
(`@experimental` in `symfony/json-schema`):

```php
public function process(
    array $definition,
    ObjectType|GenericType $type,
    Configuration $config,
    SchemaDocument $document,
    ?DefinitionParent $parent,
): array;
```

`$parent` is `null` for the root definition. A processor can only change the definition it receives;
`SchemaDocument::describe()` returns the schema of another type to reference. Processors do not run
on the inline schemas returned by a class schema resolver.

Register a processor with the
[`ApiPlatform\Metadata\AsJsonSchemaDefinitionProcessor`](https://github.com/api-platform/core/blob/main/src/Metadata/AsJsonSchemaDefinitionProcessor.php)
attribute. With autoconfiguration, the Symfony bundle adds the
`api_platform.json_schema.definition_processor` tag and throws a `RuntimeException` if the class
does not implement `DefinitionProcessorInterface`. Without autoconfiguration, tag the service
yourself.

```php
<?php
// api/src/JsonSchema/RelaxedBookDefinitionProcessor.php
namespace App\JsonSchema;

use ApiPlatform\Metadata\AsJsonSchemaDefinitionProcessor;
use App\ApiResource\Book;
use Symfony\Component\JsonSchema\Configuration;
use Symfony\Component\JsonSchema\DefinitionParent;
use Symfony\Component\JsonSchema\DefinitionProcessor\DefinitionProcessorInterface;
use Symfony\Component\JsonSchema\SchemaDocument;
use Symfony\Component\TypeInfo\Type\GenericType;
use Symfony\Component\TypeInfo\Type\ObjectType;

#[AsJsonSchemaDefinitionProcessor]
final class RelaxedBookDefinitionProcessor implements DefinitionProcessorInterface
{
    public function process(array $definition, ObjectType|GenericType $type, Configuration $config, SchemaDocument $document, ?DefinitionParent $parent): array
    {
        $class = ($type instanceof GenericType ? $type->getWrappedType() : $type)->getClassName();

        if (Book::class !== $class) {
            return $definition;
        }

        unset($definition['required']);

        return $definition;
    }
}
```

This is the logic of the built-in
[`PartialUpdateDefinitionProcessor`](https://github.com/api-platform/core/blob/main/src/JsonSchema/Generator/PartialUpdateDefinitionProcessor.php),
which drops `required` on partial updates. Ordering: `GeneratorSchemaFactory` runs
`PartialUpdateDefinitionProcessor`, `NestedOperationDefinitionProcessor` and, when a class
discriminator resolver exists, `DiscriminatorDefinitionProcessor` first, then the tagged processors
(`tagged_iterator('api_platform.json_schema.definition_processor')`). Among tagged processors, the
order follows the `priority` of the tag, higher first. The attribute has no `priority` argument, so
to set one, tag the service explicitly:

```yaml
# api/config/services.yaml
services:
    App\JsonSchema\RelaxedBookDefinitionProcessor:
        tags:
            - { name: api_platform.json_schema.definition_processor, priority: 10 }
```

When JSON-LD is enabled, the bundle registers `ApiPlatform\Hydra\JsonSchema\ItemDefinitionProcessor`
([source](https://github.com/api-platform/core/blob/main/src/Hydra/JsonSchema/ItemDefinitionProcessor.php))
the same way.

#### Output Differences

The golden tests assert the same output for both implementations, so most schemas are identical. The
generator-specific behaviors that are visible in code:

- Definition names keep the legacy pattern (`<ShortName>-<groups>_<attributes>`, `.partial`,
  `_noid`, `.jsonMergePatch`, `validation.<groups>`), computed in
  `ApiPlatformDefinitionPolicy::nameFor()`. Short-name collisions are disambiguated with more
  namespace segments, as before.
- Discriminator maps keep `enum` with a single value on the type property, and the OpenAPI 3 dialect
  keeps the `discriminator` object with `propertyName` and `mapping`
  ([`DiscriminatorDefinitionProcessor.php`](https://github.com/api-platform/core/blob/main/src/JsonSchema/Generator/DiscriminatorDefinitionProcessor.php),
  golden
  [`input_discriminator_map.json`](https://github.com/api-platform/core/blob/main/tests/Functional/JsonSchema/golden/input_discriminator_map.json)).
  The Swagger 2 dialect gets no `oneOf` or `discriminator`.
- With the flag on, the Hydra wrapper receives `$addReferencedItemBaseSchemas: true` and adds the
  `HydraItemBaseSchema` and `HydraItemBaseSchemaWithoutId` definitions to the document when a
  definition references them through `allOf`
  ([`ItemDefinitionProcessor.php`](https://github.com/api-platform/core/blob/main/src/Hydra/JsonSchema/ItemDefinitionProcessor.php)).

If a schema differs from the legacy output for your resources and the difference is not listed here,
report it on [GitHub](https://github.com/api-platform/core/issues).

## API Platform 4.4 to 5.0

5.0 removes long-deprecated APIs. Components ship with a `@beta` stability flag (for example
`"api-platform/state": "^5.0@beta"`) instead of `@alpha`. If your 4.4 install runs without
deprecation notices, most of this upgrade is a no-op; the sections below cover the changes that are
not announced by a 4.4 deprecation.

### API Platform 5.0 Breaking Changes

#### JSON:API `use_iri_as_id` Now Defaults to `false`

The default announced by the 4.4 deprecation now applies: not setting
`api_platform.jsonapi.use_iri_as_id` explicitly resolves to `false` instead of `true`. The JSON:API
`data.id` member carries the resource identifier and the IRI moves to `data.links.self`.

**Before (4.x default, `use_iri_as_id: true`)**:

```json
{
    "data": {
        "id": "/dummies/10",
        "type": "Dummy",
        "attributes": {
            "name": "Dummy #10"
        }
    }
}
```

**After (5.0 default, `use_iri_as_id: false`)**:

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
        }
    }
}
```

To keep the previous payload, set the option explicitly back to `true`.

**Symfony**:

```yaml
# api/config/packages/api_platform.yaml
api_platform:
    jsonapi:
        use_iri_as_id: true
```

**Laravel**:

```php
// config/api-platform.php
return [
    'jsonapi' => [
        'use_iri_as_id' => true,
    ],
];
```

See [JSON:API](jsonapi.md#entity-identifiers-as-resource-ids) for the full behavior, including
composite identifiers and resources without a standalone item endpoint.

#### `DeserializeProvider` No Longer Accepts a Translator

`ApiPlatform\State\Provider\DeserializeProvider` drops the
`Symfony\Contracts\Translation\TranslatorInterface` fourth constructor argument that was deprecated
in 4.4. `DenormalizationViolationFactoryInterface`, previously the fifth argument, moves to the
fourth position:

```php
public function __construct(
    ?ProviderInterface $decorated,
    SerializerInterface $serializer,
    SerializerContextBuilderInterface $serializerContextBuilder,
    ?DenormalizationViolationFactoryInterface $violationFactory = null,
)
```

**Who is affected**: anyone constructing `DeserializeProvider` by hand, or overriding the
`api_platform.state_provider.deserialize` service definition with a `TranslatorInterface` argument.
Translation of denormalization violations is entirely handled by
`DenormalizationViolationFactoryInterface` since 4.4; drop the translator argument and shift any
positional `$violationFactory` argument one position to the left.

`api-platform/state` no longer requires `symfony/translation-contracts`.

#### Deprecated APIs Removed

The following long-deprecated APIs are removed:

- **Configuration keys** — these Symfony bundle options no longer exist; remove them from
  `config/packages/api_platform.yaml`. The [configuration reference](configuration.md) lists the
  current options:

    | Removed key                            | Replacement                                                                                                         |
    | -------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
    | `validator.query_parameter_validation` | none — always on                                                                                                    |
    | `enable_link_security`                 | none — sub-resource link security is always enabled                                                                 |
    | `resource_class_directories`           | none — `#[ApiResource]` classes are autoconfigured                                                                  |
    | `graphql.graphql_playground`           | none — was already ignored                                                                                          |
    | `http_cache.invalidation.varnish_urls` | `http_cache.invalidation.urls` or `scoped_clients`                                                                  |
    | `http_cache.invalidation.xkey`         | a custom purger, see [HTTP cache invalidation](performance.md#enabling-the-built-in-http-cache-invalidation-system) |

- **`ObjectMapperProcessor`** — `ApiPlatform\State\Processor\ObjectMapperProcessor` is removed. Use
  `ApiPlatform\State\Processor\ObjectMapperInputProcessor` and
  `ApiPlatform\State\Processor\ObjectMapperOutputProcessor` instead; see [DTOs](dto.md) for the
  split responsibilities.

- **The `$distinctFormats` constructor argument** — it is removed from both
  `ApiPlatform\JsonSchema\DefinitionNameFactory` and `ApiPlatform\JsonSchema\SchemaFactory`. JSON
  Schema definition names for formats other than `json` and `merge-patch+json` are now always
  suffixed with the format. If you instantiate `SchemaFactory` positionally, its
  `$definitionNameFactory` argument moves from the seventh to the sixth position.

- **`ValidationException`'s string-message constructor** — the first constructor argument only
  accepts a `Symfony\Component\Validator\ConstraintViolationListInterface` now; the
  `string|ConstraintViolationListInterface` union and the plain-string code path are removed.

- **`ApiTestCase::$alwaysBootKernel` defaulting to `null`** — the property now defaults to `false`
  (kernel not rebooted between requests if already booted) instead of triggering a deprecation and
  always booting the kernel. Set it to `true` in your test class if you relied on the implicit
  always-boot behavior.

- **Automatic short-name deduplication** — the
  `defaults.extra_properties.deduplicate_resource_short_names` opt-in flag is removed. Resources
  sharing a `shortName` are now always deduplicated with a numeric suffix (`AttributeResource2`,
  `Employee3`, …), unconditionally, instead of raising a deprecation when two `#[ApiResource]`
  attributes shared the same `shortName` without opting in.

- **Explicit `api_assign_object_to_populate` context** — `DeserializeProvider` no longer falls back
  to computing `SerializerContextBuilderInterface::ASSIGN_OBJECT_TO_POPULATE`
  (`api_assign_object_to_populate`) from the HTTP method itself; it only assigns the loaded object
  to the denormalization context's `object_to_populate` when that flag is already set. Symfony's
  `MainController` and `DeserializeListener`, and Laravel's `ApiPlatformController`, already set it
  for `POST`, `PATCH`, and non-standard `PUT` before calling the provider, so this only matters if
  you call `DeserializeProvider::provide()` directly from a custom controller or pipeline.

- **Serializer-aware state providers** — `ApiPlatform\State\SerializerAwareProviderInterface` and
  `ApiPlatform\State\SerializerAwareProviderTrait` are removed. Inject
  `Symfony\Component\Serializer\SerializerInterface` through your provider's constructor instead of
  relying on `setSerializerLocator()`. The internal `DataProviderPass` that performed setter
  injection for these providers is removed as a consequence.

See [core#8367](https://github.com/api-platform/core/pull/8367) for the full diff.

#### Legacy PropertyInfo Type System Removed

The legacy `symfony/property-info` `Type` system is replaced by `symfony/type-info` throughout:

- `ApiProperty::$builtinTypes`, `ApiProperty::getBuiltinTypes()`, and
  `ApiProperty::withBuiltinTypes()` are removed. Use `ApiProperty::getNativeType()` /
  `withNativeType()`, which return a `Symfony\Component\TypeInfo\Type`.
- GraphQL's `TypeConverterInterface::convertType()` is removed. Implement `convertPhpType()`
  instead; it takes a `Symfony\Component\TypeInfo\Type` rather than a legacy
  `Symfony\Component\PropertyInfo\Type`.
- `ContextAwareTypeBuilderInterface::isCollection(LegacyType $type)` is removed entirely; collection
  detection is handled internally from the `Type` object.

**Who is affected**: custom `TypeConverterInterface` or `ContextAwareTypeBuilderInterface`
implementations, and any code reading `ApiProperty::getBuiltinTypes()`.

#### `PropertyAwareFilterInterface::getProperties()` Is Now a Real Interface Method

`getProperties(): ?array` was previously only documented via an `@method` docblock annotation on
`ApiPlatform\Doctrine\Common\Filter\PropertyAwareFilterInterface` (with the real method commented
out). It is now declared on the interface. Custom filters implementing
`PropertyAwareFilterInterface` without a `getProperties()` method now fail with a fatal "must
implement" error; add the method (or use `PropertyAwareFilterTrait`).

#### JSON:API Error `status` Is Now a String

`ApiPlatform\JsonApi\Serializer\ErrorNormalizer` now always casts the `status` member of a JSON:API
error object to a string, matching the
[JSON:API error object spec](https://jsonapi.org/format/#error-objects). Update any client or custom
normalizer that expects `status` to be an integer.

#### JSON-LD `/contexts/Error` and `/contexts/ConstraintViolationList` Are No Longer Special-Cased

`ApiPlatform\JsonLd\Action\ContextAction::RESERVED_SHORT_NAMES` and the hardcoded base-context
fallback for the `Error` and `ConstraintViolationList` short names are removed. Since exceptions and
validation errors have been resources since 3.2, their `@context` is now built through the normal
per-resource context loop like any other resource. The `/contexts/ConstraintViolationList` route no
longer has a producer: responses reference `/contexts/ConstraintViolation` (singular) instead.

**Who is affected**: code or tests hardcoding `/contexts/ConstraintViolationList` URLs.

#### `SerializerContextBuilder` No Longer Injects `uri_variables`

`SerializerContextBuilder::createFromRequest()` no longer populates `$context['uri_variables']` from
the request attributes. The key is still set — but only later in the state pipeline, by
`SerializeProcessor` and `DeserializeProvider`, which already had the correctly parsed values.

**Who is affected**: custom normalizers reading `$context['uri_variables']` in a context built
directly from `SerializerContextBuilder::createFromRequest()` outside the standard state pipeline
(for example, a custom controller that calls it directly). Normalizers invoked through the regular
provider/processor flow are unaffected — the key is still present by the time normalization runs.

#### `UniqueConstraintViolationException` Maps to 422 by Default

`Doctrine\DBAL\Exception\UniqueConstraintViolationException` is added to the Symfony bundle's
default `exception_to_status` map, resolving to `422 Unprocessable Entity` (alongside the
pre-existing `OptimisticLockException => 409 Conflict`). If you previously mapped this exception
yourself, or relied on it falling through to `500`, review your `exception_to_status` configuration.
See [Exception to status](errors.md#exception-to-status).

#### Doctrine Filters: `RangeFilter` Deprecated, `ComparisonFilter` Gains `[between]`

`ComparisonFilter` now natively supports `?price[between]=10..100`, covering the full range syntax
(`[gt]`/`[gte]`/`[lt]`/`[lte]`/`[between]`). `RangeFilter` is deprecated in favor of it and is
removed in 6.0; `DateFilter` and `ExistsFilter` become standalone classes (they no longer extend
`AbstractFilter`) with no change to their URL syntax. See
[Doctrine Filters](doctrine-filters.md#comparison-filter) for the full migration path.

### API Platform 5.0 Deprecations

#### `FilterInterface::getDescription()` Stays Deprecated

`ApiPlatform\Metadata\FilterInterface::getDescription()` was deprecated in 4.2 for removal in 6.0.
That removal is **deferred to 6.0** and does **not** happen in 5.0 — the method, `#[ApiFilter]`,
`Operation::$filters`, and the `AbstractFilter` base class all still work in 5.0. Only migrate off
them when you are ready to keep pace with the 6.0 timeline; see
[Doctrine Filters](doctrine-filters.md#creating-custom-doctrine-orm-filters) for the modern filter
interfaces.

### API Platform 5.0 Package Changes

The testing utilities have moved from `api-platform/symfony` to the new `api-platform/test` package.
Install it as a development dependency:

```console
composer require --dev api-platform/test:^5.0@beta
```

Update imports to use the new namespace:

```php
use ApiPlatform\Test\ApiTestCase;
```

`ApiPlatform\Symfony\Bundle\Test\ApiTestCase` remains as a deprecated compatibility shim when
`api-platform/test` is installed, but it emits a deprecation notice. The other testing utilities
have moved under the same `ApiPlatform\Test` namespace.

The removal of the internal `Request::getContentType()` fallbacks and the Symfony 6 value-resolver
compatibility interface requires no application changes.

## API Platform 4.3 to 4.4

4.4 is the last 4.x minor. It ships a single backwards-incompatible change (below); everything else
is a deprecation that keeps working until it is removed in a later major (5.0 or 6.0). Fixing the
deprecations now makes the upgrade to the next major a no-op.

### Backwards-Incompatible Changes

#### Denormalization Type Errors on Unconstrained BackedEnum Properties Revert to HTTP 400

Prior to 4.4, `BackedEnum`-typed properties received special treatment: any serializer type mismatch
during denormalization was unconditionally promoted to HTTP 422. Starting with 4.4, that implicit
promotion is replaced by a constraint-aware check.

**Who is affected**: code that relied on enum-typed properties producing 422 without any Symfony
Validator constraint (or Laravel rule) on the property.

**What to do (Symfony)**: add an explicit constraint on the enum property:

```php
use Symfony\Component\Validator\Constraints as Assert;

#[Assert\Type(Status::class)]
public Status $status;
```

Alternatively, enable Symfony Validator's
[auto-mapping](https://symfony.com/doc/current/validation/auto_mapping.html) on the resource class.
Auto-mapping generates an implicit `Type` constraint from the PHP type declaration, which is
sufficient for the 422 promotion to apply.

**What to do (Laravel)**: add a rule for the property in `rules`:

```php
#[ApiResource(
    rules: ['status' => 'required']
)]
```

Properties that already carry any constraint or rule are unaffected — they continue to produce 422.

For the full rule tables and additional details, see
[Constraint-Aware 422 for Denormalization Errors](../symfony/validation.md#constraint-aware-422-for-denormalization-errors)
(Symfony) and the equivalent section in the
[Laravel validation guide](../laravel/validation.md#constraint-aware-422-for-denormalization-errors).

### Deprecations

#### Legacy Doctrine Filters

The legacy Doctrine filter API is deprecated in favor of parameter-based filters declared with the
`#[QueryParameter]` attribute. The `#[ApiFilter]` attribute, the `Operation::$filters` property, and
the `AbstractFilter` base class (Doctrine ORM and MongoDB ODM) are all deprecated and removed in
6.0.

There are two kinds of migration:

- **Replaced filters** — removed in 6.0, swap the class:

    | Legacy filter                                        | Replacement                                                                     |
    | ---------------------------------------------------- | ------------------------------------------------------------------------------- |
    | `SearchFilter`                                       | `ExactFilter` / `PartialSearchFilter` / `IriFilter` (depending on the strategy) |
    | `BooleanFilter`, `NumericFilter`, `BackedEnumFilter` | `ExactFilter`                                                                   |
    | `OrderFilter`                                        | `SortFilter`                                                                    |

- **Kept filters** — `DateFilter`, `RangeFilter` and `ExistsFilter` survive. Only the way you
  _declare_ them is deprecated: move the declaration from `#[ApiFilter]` to `#[QueryParameter]`. The
  class name and the URL syntax stay the same (drop-in).

`ComparisonFilter` and `OrFilter` are now stable (no longer experimental) and are the recommended
building blocks for comparison and disjunction filtering.

A codemod automates the rewrite of `#[ApiFilter]` declarations to `#[QueryParameter]`:

```console
bin/console api:upgrade-filter
```

See the [filter migration guide](doctrine-filters.md#migrating-from-apifilter-to-queryparameter) for
the full table and before/after examples.

> [!TIP] When instantiating a filter inside a `QueryParameter`, always use named arguments
> (`new DateFilter(nullManagement: ...)` rather than positional). Filter constructors are refined
> across versions; named arguments keep your declarations forward-compatible.

#### JSON:API `use_iri_as_id`

Not setting `api_platform.jsonapi.use_iri_as_id` explicitly is deprecated. The default changes from
`true` to `false` in 5.0. Set it explicitly to silence the deprecation and lock in the behavior you
want:

```yaml
# api/config/packages/api_platform.yaml
api_platform:
    jsonapi:
        use_iri_as_id: true # keep IRIs as the "id" field; set to false to use entity identifiers
```

#### Security `AccessDeniedException`

`ApiPlatform\Symfony\Security\Exception\AccessDeniedException` is deprecated. Use
`ApiPlatform\Metadata\Exception\AccessDeniedException` instead.

#### Denormalization Moved Out of the Item Normalizers

The item normalizers no longer denormalize. Calling `denormalize()` on one of them triggers a
deprecation, and the denormalization code moves to a new `ItemDenormalizer` class in the same
namespace:

| Deprecated denormalization entry point          | Replacement                                       |
| ----------------------------------------------- | ------------------------------------------------- |
| `ApiPlatform\Serializer\ItemNormalizer`         | `ApiPlatform\Serializer\ItemDenormalizer`         |
| `ApiPlatform\JsonLd\Serializer\ItemNormalizer`  | `ApiPlatform\JsonLd\Serializer\ItemDenormalizer`  |
| `ApiPlatform\JsonApi\Serializer\ItemNormalizer` | `ApiPlatform\JsonApi\Serializer\ItemDenormalizer` |
| `ApiPlatform\GraphQl\Serializer\ItemNormalizer` | `ApiPlatform\GraphQl\Serializer\ItemDenormalizer` |

This affects you only if you decorate or extend one of these classes to change how API Platform
reads an incoming payload. If you decorate a normalizer service to alter denormalization, decorate
the matching denormalizer service instead:

| Format   | Denormalizer service                        |
| -------- | ------------------------------------------- |
| Default  | `api_platform.serializer.denormalizer.item` |
| JSON-LD  | `api_platform.jsonld.denormalizer.item`     |
| JSON:API | `api_platform.jsonapi.denormalizer.item`    |
| GraphQL  | `api_platform.graphql.denormalizer.item`    |

Decoration that only changes normalization keeps working without a change.

## API Platform 4.2 to 4.3

### Breaking Changes

#### Doctrine Filters Require Explicit `property`

Doctrine parameter-based filters (`ExactFilter`, `IriFilter`, `PartialSearchFilter`, `UuidFilter`)
now throw `InvalidArgumentException` if the `property` attribute is missing. If you have filter
parameters without an explicit `property`, you must either add one or use the `:property`
placeholder in your parameter name.

```php
// Before (would silently work without property):
#[ApiFilter(ExactFilter::class)]

// After (property is required):
#[ApiFilter(ExactFilter::class, property: 'name')]
// Or use the :property placeholder in the parameter name
```

#### Readonly Doctrine Entities Lose PUT & PATCH

Entities marked as readonly via Doctrine metadata (`$classMetadata->markReadOnly()`) no longer
expose PUT and PATCH operations. Clients sending PUT/PATCH to these resources will receive a 404. If
you need write operations on readonly entities, explicitly define them in your `ApiResource`
attribute.

#### JSON-LD `@type` with `output` and `itemUriTemplate`

When using `output` with `itemUriTemplate` on a collection operation, the JSON-LD `@type` now uses
the resource class name instead of the output DTO class name for semantic consistency with
`itemUriTemplate` behavior. Update any client code that relies on the DTO class name in `@type`.

### Behavioral Changes

#### `isGranted` Evaluated Before Provider

Security expressions are now evaluated before the state provider runs. Expressions that do not
reference the `object` variable will be checked at the `pre_read` stage, improving security by
preventing unnecessary database queries on unauthorized requests. Expressions that reference
`object` still wait for the provider to resolve the entity. Review any security expressions that
relied on provider side-effects running before authorization.

#### Hydra Class `@id` Now Always Uses `#ShortName`

Hydra documentation classes now consistently use `#ShortName` as their `@id` instead of schema.org
type URIs (e.g. `schema:Product`). Semantic types configured via `types` are now exposed through
`rdfs:subClassOf`. Clients should expect class `@id` and property range changes in the Hydra
documentation if resources had custom `types` configured.

#### LDP-Compliant Response Headers

API responses now include `Allow` and `Accept-Post` headers per the Linked Data Platform
specification. These are informational headers that help clients discover API capabilities and
should not break existing integrations.

## API Platform 3.4

Remove the `keep_legacy_inflector`, the `event_listeners_backward_compatibility_layer` and the
`rfc_7807_compliant_errors` flag:

```diff
api_platform:
-        event_listeners_backward_compatibility_layer: false
-        keep_legacy_inflector: false
        extra_properties:
-            standard_put: true
-            rfc_7807_compliant_errors: true
```

If you use a custom normalizer for validation exception use:

```yaml
api_platform:
    validator:
        legacy_validation_exception: true
```

Indeed, we will throw another validation class in API Platform 4 we will throw
`ApiPlatform\Validator\Exception\ValidationException` instead of
`ApiPlatform\Symfony\Validator\Exception\ValidationException`

It's really important to add the `use_symfony_listeners` flag, set to `true` if you use Symfony
listeners or controllers:

```yaml
api_platform:
    use_symfony_listeners: false
```

The `keep_legacy_inflector` flag will be removed from API Platform 4, you need to fix your issues
first. In API Platform 3.4, the Inflector is available as a service that you can configure through:

```yaml
api_platform:
    inflector: api_platform.metadata.inflector
```

Implement the `ApiPlatform\Metadata\InflectorInterface` if you need to tweak its behavior.

We added an `hydra_prefix` configuration as the `hydra:` prefix will be removed by default in API
Platform 4:

```yaml
api_platform:
    serializer:
        hydra_prefix: false
```

Standard PUT is now `true` by default, you can change its value using:

```yaml
api_platform:
    defaults:
        extra_properties:
            standard_put: true
```

We recommend using the standalone API Platform packages instead of the Core monolithic repository.

Update your `composer.json` like that:

```patch
 {
     "require": {
-        "api-platform/core": "^3",
+        "api-platform/symfony": "^3 || ^4"
+        // also add the extra packages you need, like "api-platform/doctrine-orm"
     }
 }
```

## API Platform 3.1/3.2

This is the recommended configuration for API Platform 3.2. We review each of these changes in this
document.

```yaml
api_platform:
    title: Hello API Platform
    version: 1.0.0
    formats:
        jsonld: ["application/ld+json"]
    docs_formats:
        jsonld: ["application/ld+json"]
        jsonopenapi: ["application/vnd.openapi+json"]
        html: ["text/html"]
    defaults:
        stateless: true
        cache_headers:
            vary: ["Content-Type", "Authorization", "Origin"]
        extra_properties:
            standard_put: true
            rfc_7807_compliant_errors: true
    event_listeners_backward_compatibility_layer: false
    keep_legacy_inflector: false
```

### Formats

We noticed that API Platform was enabling `json` by default because of our OpenAPI support. We
introduced the new `application/vnd.openapi+json`. Therefore if you want `json` you need to
explicitly handle it:

```yaml
formats:
    json: ["application/json"]
```

You can also remove documentations you're not using via the new `docs_formats`.

A new option `error_formats` is also used for content negotiation.

### Event listeners

For new users we recommend to use

```yaml
event_listeners_backward_compatibility_layer: false
```

This allows API Platform to not use http kernel event listeners. It also allows you to force options
like `read: true` or `validate: true`. This simplifies use cases like
[validating a delete operation](https://api-platform.com/docs/v3.2/guides/delete-operation-with-validation/)
Event listeners will not get removed and are not deprecated, they'll use our providers and
processors in a future version.

### Inflector

We're switching to `symfony/string`
[inflector](https://symfony.com/doc/current/components/string.html#inflector), to keep using
`doctrine/inflector` use:

```yaml
keep_legacy_inflector: true
```

We strongly recommend that you use your own inflector anyways with a
[PathSegmentNameGenerator](https://github.com/api-platform/core/blob/f776f11fd23e5397a65c1355a9ebcbb20afac9c2/src/Metadata/Operation/UnderscorePathSegmentNameGenerator.php).

### Errors

```yaml
defaults:
    extra_properties:
        rfc_7807_compliant_errors: true
```

As this is an `extraProperties` it's configurable per resource/operation. This is improving the
compatibility of Hydra errors with JSON problem. It also enables new extension points on
[Errors](https://api-platform.com/docs/v3.2/core/errors/) such as
[Error provider](https://api-platform.com/docs/v3.2/guides/error-provider/) and
[Error Resource](https://api-platform.com/docs/v3.2/guides/error-resource/).

### OpenApi context

You may want to convert your openApiContext to openapi, doing so is quite fastidious, @lyrixx
created a rector script to help if needed:

[https://github.com/lyrixx/rector-apip-openapi](https://github.com/lyrixx/rector-apip-openapi)
