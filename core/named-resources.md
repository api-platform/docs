# Named Resources (Experimental)

> [!WARNING] This feature is experimental and opt-in. It can change in a minor release. It is
> implemented in [api-platform/core#8989](https://github.com/api-platform/core/pull/8989) (reads),
> [#8990](https://github.com/api-platform/core/pull/8990) (writes),
> [#8991](https://github.com/api-platform/core/pull/8991) (validation) and
> [#8997](https://github.com/api-platform/core/pull/8997) (resources identified by a name), from the
> [RFC api-platform/core#8791](https://github.com/api-platform/core/issues/8791). Classes used as
> resources are not affected.

A named resource is a resource identified by a name instead of a PHP class. Use it when resources
are defined at runtime, for example stored in a database, and no PHP class exists for each of them.

The name is a string such as `DynamicFaq`. It takes the place of the resource class in the metadata
factories, the IRI converter and the serializer. Objects that belong to a named resource implement
`ApiPlatform\Metadata\ResourceAwareInterface` and return the name from `getResource()`.

Support depends on the framework and on the feature:

| Feature                                                           | Symfony | Laravel  |
| ----------------------------------------------------------------- | ------- | -------- |
| Declaring a resource (metadata, routes, OpenAPI)                  | yes     | yes      |
| `getResourceFromIri()`                                            | yes     | yes      |
| Reading through the serializer (`GET`, relations, IRI generation) | yes     | untested |
| Writing (`POST`, `PUT`, `PATCH`)                                  | yes     | no       |
| Validation with `ApiProperty` `constraints`                       | yes     | no       |

"no" means the code is registered by the Symfony bundle only, "untested" means no Laravel test
covers it, see [Limits](#limits).

## Declaring a Named Resource

API Platform does not read named resources from attributes. Declare them by decorating four
services:

| Decorated service                            | Returns                                         |
| -------------------------------------------- | ----------------------------------------------- |
| `ResourceNameCollectionFactoryInterface`     | the names, added to the ones found for classes  |
| `ResourceMetadataCollectionFactoryInterface` | an `ApiResource` with its operations for a name |
| `PropertyNameCollectionFactoryInterface`     | the property names of a name                    |
| `PropertyMetadataFactoryInterface`           | an `ApiProperty` for each property of a name    |

A name must be part of the resource name collection: `ResourceClassResolver::isResourceClass()` only
accepts a name that this collection contains.

The following definitions describe a `DynamicFaq` resource:

```php
<?php
// api/src/Resource/FaqDefinitions.php
namespace App\Resource;

use ApiPlatform\Metadata\ApiProperty;
use ApiPlatform\Metadata\ApiResource;
use ApiPlatform\Metadata\DynamicResource;
use ApiPlatform\Metadata\Get;
use ApiPlatform\Metadata\GetCollection;
use ApiPlatform\Metadata\Link;
use ApiPlatform\Metadata\Operation;
use ApiPlatform\Metadata\Patch;
use ApiPlatform\Metadata\Post;
use ApiPlatform\Metadata\Put;
use Symfony\Component\TypeInfo\Type;
use Symfony\Component\Validator\Constraints\Length;

final class FaqDefinitions
{
    public const FAQ = 'DynamicFaq';

    /**
     * @return array<string, ApiProperty>
     */
    public static function properties(): array
    {
        return [
            'id' => new ApiProperty(identifier: true, readable: true, writable: false, nativeType: Type::int()),
            'question' => new ApiProperty(readable: true, writable: true, required: true, nativeType: Type::string()),
            'answer' => new ApiProperty(readable: true, writable: true, nativeType: Type::string(), constraints: [new Length(max: 20)]),
        ];
    }

    public static function resource(): ApiResource
    {
        $name = self::FAQ;
        $link = new Link(fromClass: $name, identifiers: ['id'], parameterName: 'id');

        return new ApiResource(
            class: $name,
            shortName: $name,
            operations: [
                new Get(class: $name, shortName: $name, name: $name.'_get', uriTemplate: '/dynamic/faq/{id}', uriVariables: ['id' => $link], provider: [self::class, 'provide']),
                new GetCollection(class: $name, shortName: $name, name: $name.'_get_collection', uriTemplate: '/dynamic/faq', provider: [self::class, 'provide']),
                new Post(class: $name, shortName: $name, name: $name.'_post', uriTemplate: '/dynamic/faq', processor: [self::class, 'process']),
                new Put(class: $name, shortName: $name, name: $name.'_put', uriTemplate: '/dynamic/faq/{id}', uriVariables: ['id' => $link], provider: [self::class, 'provide'], processor: [self::class, 'process']),
                new Patch(class: $name, shortName: $name, name: $name.'_patch', uriTemplate: '/dynamic/faq/{id}', uriVariables: ['id' => $link], provider: [self::class, 'provide'], processor: [self::class, 'process']),
            ],
        );
    }

    public static function provide(Operation $operation, array $uriVariables = []): DynamicResource|array|null
    {
        $items = [
            1 => new DynamicResource(self::FAQ, ['id' => 1, 'question' => 'What is API Platform?', 'answer' => 'A framework.']),
            2 => new DynamicResource(self::FAQ, ['id' => 2, 'question' => 'Is it free?', 'answer' => 'Yes.']),
        ];

        if ($operation instanceof GetCollection) {
            return array_values($items);
        }

        return $items[(int) $uriVariables['id']] ?? null;
    }

    public static function process(mixed $data, Operation $operation, array $uriVariables = []): mixed
    {
        if ($data instanceof DynamicResource) {
            $data->__set('id', $operation instanceof Post ? 3 : (int) $uriVariables['id']);
        }

        return $data;
    }
}
```

Each decorator returns the result for the name it knows and delegates to the decorated service for
any other value:

```php
<?php
// api/src/Resource/FaqPropertyNameCollectionFactory.php
namespace App\Resource;

use ApiPlatform\Metadata\Property\Factory\PropertyNameCollectionFactoryInterface;
use ApiPlatform\Metadata\Property\PropertyNameCollection;

final class FaqPropertyNameCollectionFactory implements PropertyNameCollectionFactoryInterface
{
    public function __construct(private readonly PropertyNameCollectionFactoryInterface $decorated)
    {
    }

    public function create(string $resourceClass, array $options = []): PropertyNameCollection
    {
        if (FaqDefinitions::FAQ !== $resourceClass) {
            return $this->decorated->create($resourceClass, $options);
        }

        return new PropertyNameCollection(array_keys(FaqDefinitions::properties()));
    }
}
```

The other three follow the same shape: the name collection factory returns
`new ResourceNameCollection([...$names, FaqDefinitions::FAQ], $collected)`, the metadata collection
factory returns `new ResourceMetadataCollection($resourceClass, [FaqDefinitions::resource()])`, and
the property metadata factory returns `FaqDefinitions::properties()[$property]` or throws
`ApiPlatform\Metadata\Exception\PropertyNotFoundException`.

On Symfony, register the decorators with the priorities used by the test application:

```yaml
# api/config/services.yaml
services:
    App\Resource\FaqResourceNameCollectionFactory:
        decorates: api_platform.metadata.resource.name_collection_factory
        decoration_priority: -20
        arguments: ["@.inner"]

    App\Resource\FaqResourceMetadataCollectionFactory:
        decorates: api_platform.metadata.resource.metadata_collection_factory
        decoration_priority: 1500
        arguments: ["@.inner"]

    App\Resource\FaqPropertyNameCollectionFactory:
        decorates: api_platform.metadata.property.name_collection_factory
        decoration_priority: -5
        arguments: ["@.inner"]

    App\Resource\FaqPropertyMetadataFactory:
        decorates: api_platform.metadata.property.metadata_factory
        decoration_priority: -5
        arguments: ["@.inner"]
```

The metadata collection factory at priority `1500` wraps the innermost factory
(`api_platform.metadata.resource.metadata_collection_factory.attributes`), so the other core
factories still process the `ApiResource` it returns.

On Laravel, extend the same services with `$app->extend()`. The innermost resource metadata factory
is exposed as `api_platform.metadata.resource.metadata_collection_factory.attributes`:

```php
<?php
// app/Providers/AppServiceProvider.php
$this->app->extend(ResourceNameCollectionFactoryInterface::class, static fn (ResourceNameCollectionFactoryInterface $inner) => new FaqResourceNameCollectionFactory($inner));
$this->app->extend('api_platform.metadata.resource.metadata_collection_factory.attributes', static fn (ResourceMetadataCollectionFactoryInterface $inner) => new FaqResourceMetadataCollectionFactory($inner));
$this->app->extend(PropertyNameCollectionFactoryInterface::class, static fn (PropertyNameCollectionFactoryInterface $inner) => new FaqPropertyNameCollectionFactory($inner));
$this->app->extend(PropertyMetadataFactoryInterface::class, static fn (PropertyMetadataFactoryInterface $inner) => new FaqPropertyMetadataFactory($inner));
```

Set the following on every operation, the definitions of the test application do:

- `class` and `shortName`: the name
- `name`: a unique operation name, the name is not derived for you
- `uriTemplate`, and `uriVariables` with a `Link` whose `fromClass` is the name
- `provider` and `processor`, as the definitions above do. With a Doctrine ORM entity,
  `stateOptions` replaces them for reads, see below

Global `defaults` (`api_platform.defaults` on Symfony, `api-platform.defaults` on Laravel, for
example Laravel's `route_prefix`) only apply to resources declared with attributes. Apply them
yourself in the `ApiResource` you build.

## Reading

A state provider returns objects that implement `ResourceAwareInterface`.
`ApiPlatform\Metadata\DynamicResource` is the default implementation: a final class holding an
`array` of values, read and written with `__get()`/`__set()` and exported with `toArray()`.

```php
<?php
// api/src/Resource/FaqDefinitions.php
new DynamicResource('DynamicFaq', ['id' => 1, 'question' => 'What is API Platform?']);
```

For such an object, `getObjectClass()` returns `getResource()` instead of the PHP class. The IRI
converter, the identifiers extractor and the resource class resolver therefore handle it as an
instance of the named resource:

```http
GET /dynamic/faq/1 HTTP/1.1
Accept: application/ld+json
```

```json
{
    "@id": "/dynamic/faq/1",
    "@type": "DynamicFaq",
    "id": 1,
    "question": "What is API Platform?",
    "answer": "A framework."
}
```

A property typed with a named resource, `Type::object('DynamicFaq')`, is serialized as the IRI of
the related object when `readableLink` is `false`: `"faq": "/dynamic/faq/1"`.

`IriConverterInterface::getResourceFromIri('/dynamic/faq/1')` returns the object produced by the
provider.

### Doctrine ORM

A named resource can read from a Doctrine ORM entity through `stateOptions`, the entity class is
used for the query and the resource name stays the identity of the resource:

```php
<?php
// api/src/Resource/OrmFaqDefinitions.php
use ApiPlatform\Doctrine\Orm\State\Options;
use ApiPlatform\Metadata\Get;

new Get(class: 'DynamicOrmFaq', shortName: 'DynamicOrmFaq', name: 'DynamicOrmFaq_get', uriTemplate: '/dynamic/orm_faq/{id}', uriVariables: ['id' => $link], stateOptions: new Options(entityClass: Faq::class));
```

Only `Get` and `GetCollection` are covered.

## Writing

On Symfony, `ApiPlatform\Serializer\NamedResourceDenormalizer` denormalizes a type that is not a
class or an interface and that the resource class resolver knows as a resource. It follows these
steps:

1. It takes the record from the `object_to_populate` context key when it is a
   `ResourceAwareInterface` of the same name. A provider result is such a record on `PUT` and
   `PATCH`.
2. Otherwise, it creates the record with `ApiPlatform\Serializer\ResourceInstantiatorInterface`.
3. It delegates to the item normalizer of the format with the record class as type, and the name in
   the `resource_class` context key.

The default instantiator, `ApiPlatform\Serializer\DynamicResourceInstantiator`, returns a
`DynamicResource` with every property of the name set to `null`. It is registered as the
`api_platform.serializer.resource_instantiator` service.

To use another record class, implement `ResourceInstantiatorInterface` and decorate that service.
The record must implement `ResourceAwareInterface`:

```php
<?php
// api/src/Resource/FaqInstantiator.php
namespace App\Resource;

use ApiPlatform\Metadata\ResourceAwareInterface;
use ApiPlatform\Serializer\ResourceInstantiatorInterface;

final class FaqInstantiator implements ResourceInstantiatorInterface
{
    public function instantiate(string $resource, array $context = []): ResourceAwareInterface
    {
        return new FaqRecord($resource);
    }
}
```

```yaml
# api/config/services.yaml
services:
    App\Resource\FaqInstantiator:
        decorates: api_platform.serializer.resource_instantiator
```

With the definitions above:

```http
POST /dynamic/faq HTTP/1.1
Accept: application/ld+json
Content-Type: application/ld+json

{"question": "New?", "answer": "Yes."}
```

The response is `201` with `@id` `/dynamic/faq/3`. `PUT /dynamic/faq/1` and `PATCH /dynamic/faq/1`
(`Content-Type: application/merge-patch+json`) return `200`. A property that is not in the payload
stays `null` on `POST` and keeps the provider's value on `PATCH`.

Persisting is up to the processor. The processor receives the record as `$data` and returns the
object to serialize.

## Validating

Validation is available on Symfony. API Platform adds
`ApiPlatform\Symfony\Validator\Constraints\ResourceConstraint` to `ResourceAwareInterface` through a
validator loader. Symfony applies it to every object that implements the interface. The validator
does nothing when the object's resource is a class.

For each property of the name, `ResourceConstraintValidator` validates the value with:

- `NotNull` when the `ApiProperty` is `required`
- the objects of the `ApiProperty` `constraints` option

`constraints` is an experimental `list<object>` of `Symfony\Component\Validator\Constraint`
instances. It is read for named resources only: the validator returns early for a resource that is a
class, so `constraints` has no effect on class resources.

```php
<?php
// api/src/Resource/FaqDefinitions.php
use ApiPlatform\Metadata\ApiProperty;
use Symfony\Component\Validator\Constraints\Length;

new ApiProperty(readable: true, writable: true, nativeType: Type::string(), constraints: [new Length(max: 20)]);
```

An invalid payload returns `422` with the violations, the `propertyPath` is the property name:

```json
{
    "violations": [{ "propertyPath": "question" }]
}
```

The constraint is registered in the `Default` validation group: constraints do not run when an
operation validates other groups only. The property constraints are validated in the group of the
current validation context.

## Limits

The code and tests cover the following only:

- Symfony reads, writes and validation, with the JSON-LD format (`application/ld+json`). OpenAPI
  documentation is covered on Symfony and Laravel.
- Laravel: metadata, routes, `getResourceFromIri()` and OpenAPI. `NamedResourceDenormalizer`,
  `ResourceInstantiatorInterface` and `ResourceConstraint` are registered by the Symfony bundle
  only. The Laravel test record does not implement `ResourceAwareInterface`.
- Doctrine ORM: `GET` item and collection through `stateOptions`. Persisting and removing are not
  covered. For Doctrine ODM, the metadata factories accept a name, routes, IRIs and OpenAPI are
  covered on MongoDB, reading documents is not.

No code or test handles a named resource in:

- GraphQL
- HAL and JSON:API (the denormalizer passes the format to the item normalizer, but no test uses
  them)
- HTTP cache invalidation, Mercure and security

`ResourceClassResolver` and `NamedResourceDenormalizer` cache their answer per name and have no
reset method. Declare the names before the first request of the process and do not change them
afterwards.

## Metadata Factories and Classes

The metadata factories no longer assume a resource is a class: parameters are not read from
properties, filters are not resolved for a name that no inner factory declared, and the Doctrine
metadata factories check `class_exists()` before `getManagerForClass()`. A resource that is a class
behaves as before.
