# Parameters and Filters

For documentation on the specific filter implementations available for your persistence layer,
please refer to the following pages:

- **[Doctrine Filters](../core/doctrine-filters.md)**
- **[Elasticsearch Filters](../core/elasticsearch-filters.md)**

API Platform provides a generic and powerful system to apply filters, sort criteria, and handle
other request parameters. This system is primarily managed through **Parameter attributes**
(`#[QueryParameter]` and `#[HeaderParameter]`), which allow for detailed and explicit configuration
of how an API consumer can interact with a resource.

These parameters can be linked to **Filters**, which are classes that contain the logic for applying
criteria to your persistence backend (like Doctrine ORM or MongoDB ODM).

You can declare parameters on a resource class to apply them to all operations, or on a specific
operation for more granular control. When parameters are enabled, they automatically appear in the
Hydra, [OpenAPI](openapi.md) and [GraphQL](graphql.md) documentations.

<p align="center" class="symfonycasts"><a href="https://symfonycasts.com/screencast/api-platform/filters?cid=apip"><img src="../symfony/images/symfonycasts-player.png" alt="Filtering and Searching screencast"><br>Watch the Filtering & Searching screencast</a></p>

> [!WARNING] For maximum flexibility and to ensure future compatibility, it is strongly recommended
> to configure your filters via the parameters attribute using `QueryParameter`. The legacy method
> using the `ApiFilter` attribute is not recommended.

## Declaring Parameters

The recommended way to define parameters is by using Parameter attributes directly on a resource
class or on an operation. API Platform provides two main types of Parameter attributes based on
their location (matching the OpenAPI `in` configuration):

- `ApiPlatform\Metadata\QueryParameter`: For URL query parameters (e.g., `?name=value`).
- `ApiPlatform\Metadata\HeaderParameter`: For HTTP headers (e.g., `Custom-Header: value`).

### List of Available Filters

When defining a `QueryParameter`, you must specify the filtering logic using the `filter` option.

Here is a list of available filters you can use. You can pass the filter class name (recommended) or
a new instance:

- **`SortFilter`**: For sorting results by a single property. Designed exclusively for use with
  `QueryParameter`. Supports dot notation for nested/related properties and the `nullsComparison`
  option. Recommended over `OrderFilter` for new code.
    - Usage: `new QueryParameter(filter: new SortFilter(), property: 'name')`
- **`DateFilter`**: For filtering by date intervals (e.g., `?createdAt[after]=...`).
    - Usage: `new QueryParameter(filter: DateFilter::class)`
- **`ExactFilter`**: For exact value matching. Supports dot notation for nested properties.
    - Usage: `new QueryParameter(filter: ExactFilter::class)`
- **`PartialSearchFilter`**: For partial string matching (SQL `LIKE %...%`). Supports dot notation
  for nested properties.
    - Usage: `new QueryParameter(filter: PartialSearchFilter::class)`
- **`StartSearchFilter`**: For prefix matching (`LIKE value%`). Supports dot notation for nested
  properties. See the [Doctrine Filters documentation](doctrine-filters.md#start-search-filter) for
  case-sensitivity defaults.
    - Usage: `new QueryParameter(filter: StartSearchFilter::class)`
- **`EndSearchFilter`**: For suffix matching (`LIKE %value`). Supports dot notation for nested
  properties. See the [Doctrine Filters documentation](doctrine-filters.md#end-search-filter) for
  case-sensitivity defaults.
    - Usage: `new QueryParameter(filter: EndSearchFilter::class)`
- **`WordStartSearchFilter`** (Doctrine ORM/ODM only, no Laravel/Eloquent equivalent): Matches
  fields containing a word that starts with the value. Supports dot notation for nested properties.
  See the [Doctrine Filters documentation](doctrine-filters.md#word-start-search-filter) for
  details.
    - Usage: `new QueryParameter(filter: WordStartSearchFilter::class)`
- **`IriFilter`**: For filtering by IRIs (e.g., relations). Supports dot notation for nested
  associations.
    - Usage: `new QueryParameter(filter: IriFilter::class)`
- **`ComparisonFilter`**: A decorator that wraps an equality filter (`ExactFilter`, or `UuidFilter`
  with Doctrine ORM) to add `gt`, `gte`, `lt`, `lte`, `ne`, and a native `between`
  (`[between]=X..Y`) operator. Recommended for numeric comparisons. (`DateFilter` is kept as a
  drop-in filter — see below; `RangeFilter` is deprecated in its favor.)
    - Usage:
      `new QueryParameter(filter: new ComparisonFilter(new ExactFilter()), property: 'price')`
- **`FreeTextQueryFilter`**: Applies a filter across multiple properties using a single parameter.
    - Usage:
      `new QueryParameter(filter: new FreeTextQueryFilter(new PartialSearchFilter()), properties: ['name', 'description'])`
- **`OrFilter`**: A decorator that forces a filter to combine criteria with `OR` instead of `AND`.
    - Usage:
      `new QueryParameter(filter: new OrFilter(new ExactFilter()), properties: ['name', 'ean'])`
- **`ChainFilter`** (Doctrine ORM/ODM only): Composes several filters on a single parameter key;
  each wrapped filter self-selects by the shape of the value. See the
  [Doctrine Filters documentation](doctrine-filters.md#chain-filter) for details.
    - Usage:
      `new QueryParameter(filter: new ChainFilter([new ExactFilter(), new DateFilter()]), property: 'birthdate')`
- **`SubtypeFilter`** (Doctrine ORM only, since API Platform 5.1): Decorates a filter to apply it to
  a property declared on a subclass of a Doctrine inheritance hierarchy. See the
  [Doctrine Filters documentation](doctrine-filters.md#subtype-filter) for details.
    - Usage:
      `new QueryParameter(filter: new SubtypeFilter(Car::class, new ExactFilter()), property: 'seats')`
- **`BooleanFilter`**: For boolean field filtering (legacy, `ExactFilter` is recommended instead).
    - Usage: `new QueryParameter(filter: BooleanFilter::class)`
- **`NumericFilter`**: For numeric field filtering (legacy, `ExactFilter` or `ComparisonFilter` is
  recommended instead).
    - Usage: `new QueryParameter(filter: NumericFilter::class)`
- **`RangeFilter`**: For range-based filtering. **Deprecated since 4.4, removed in 6.0** — use
  `ComparisonFilter` wrapping `ExactFilter` instead.
    - Usage: `new QueryParameter(filter: RangeFilter::class)`
- **`ExistsFilter`**: For checking existence of nullable values.
    - Usage: `new QueryParameter(filter: ExistsFilter::class)`
- **`OrderFilter`**: For sorting results (legacy, `SortFilter` is recommended instead).
    - Usage: `new QueryParameter(filter: OrderFilter::class)`

> [!TIP] Always check the specific documentation for your persistence layer (Doctrine ORM, MongoDB
> ODM, Laravel Eloquent) to see the exact namespace and available options for these filters.

### How Modern Filters Work

Modern filters (those that do **not** extend `AbstractFilter`) are designed around a clear
separation between **metadata time** and **runtime**.

**At metadata time** (`ParameterResourceMetadataCollectionFactory`), when the application boots:

- **`:property` placeholders are expanded**: A parameter key like `'search[:property]'` is expanded
  into one concrete parameter per property (e.g., `search[title]`, `search[author]`). Properties are
  auto-discovered from the entity or explicitly listed via the `properties` option.
- **Nested property paths are resolved**: Dot-notation properties (e.g., `author.name`) are
  validated against entity metadata and association chains are stored so they don't need to be
  re-resolved on every request.
- **OpenAPI and JSON Schema documentation is extracted**: Filters implementing
  `OpenApiParameterFilterInterface` or `JsonSchemaFilterInterface` provide their documentation once
  during metadata collection.

**At runtime** (`ParameterExtension`), when a request comes in:

- The extension simply reads the parameter value from the request, injects dependencies
  (`ManagerRegistry`, `Logger`) if needed, and calls `$filter->apply()`. All the metadata work has
  already been done.

This design has two benefits for developers:

1. **Less boilerplate**: You declare
   `'price' => new QueryParameter(filter: new ComparisonFilter(new ExactFilter()))` and the
   framework handles property discovery, OpenAPI documentation, JSON Schema generation, and
   association traversal automatically.
2. **Better performance**: Expensive metadata operations (property resolution, association chain
   walking, schema generation) happen once at boot time and are cached, keeping the per-request hot
   path minimal.

Legacy filters extending `AbstractFilter` predate this architecture. They mix metadata concerns with
runtime logic and require service injection (`ManagerRegistry`, `NameConverter`) that can fail when
instantiated with `new` inside an attribute. See the
[migration guide](doctrine-filters.md#migrating-from-apifilter-to-queryparameter) for how to
upgrade.

### Global Default Parameters

Instead of repeating the same parameter configuration on every resource, you can define global
default parameters that are automatically applied to all resources. This is done via the `defaults`
key in your API Platform configuration.

Add a `parameters` map under `defaults` in your API Platform configuration. In Symfony, entries can
either use the fully-qualified parameter class name as their key, or use a custom name and specify
the class explicitly with the `class` option.

```yaml
# Symfony: api/config/packages/api_platform.yaml
api_platform:
    defaults:
        parameters:
            ApiPlatform\Metadata\HeaderParameter:
                key: "API-Token"
                required: true
                description: "API authentication token"

            ApiPlatform\Metadata\QueryParameter:
                key: "api_version"
                required: false
                description: "API version"
```

To define multiple global parameters using the same parameter class, use named entries with an
explicit `class`:

```yaml
# Symfony: api/config/packages/api_platform.yaml
api_platform:
    defaults:
        parameters:
            api_token:
                class: ApiPlatform\Metadata\HeaderParameter
                key: "API-Token"
                required: true
                description: "API authentication token"

            request_id:
                class: ApiPlatform\Metadata\HeaderParameter
                key: "Request-ID"
                required: false
                description: "A unique request identifier"
```

The name of a named entry is only a configuration identifier. The `key` option defines the parameter
name exposed at runtime.

```php
<?php
// Laravel: config/api-platform.php
return [
    'defaults' => [
        'parameters' => [
            \ApiPlatform\Metadata\HeaderParameter::class => [
                'key' => 'API-Token',
                'required' => true,
                'description' => 'API authentication token',
            ],
            \ApiPlatform\Metadata\QueryParameter::class => [
                'key' => 'api_version',
                'required' => false,
                'description' => 'API version',
            ],
        ],
    ],
];
```

Every resource will automatically expose these parameters on all their operations.

You can declare a parameter on the resource class to make it available for all its operations:

```php
<?php
// api/src/Resource/Book.php
namespace App\Resource;

use ApiPlatform\Metadata\ApiResource;
use ApiPlatform\Metadata\QueryParameter;

#[ApiResource]
#[QueryParameter(key: 'author')]
class Book
{
    // ...
}
```

Or you can declare it on a specific operation for more targeted use cases:

```php
<?php
// api/src/Resource/Friend.php
namespace App\Resource;

use ApiPlatform\Metadata\ApiResource;
use ApiPlatform\Metadata\Get;
use ApiPlatform\Metadata\HeaderParameter;
use ApiPlatform\Metadata\QueryParameter;

#[ApiResource(
    operations: [
        new GetCollection(
            parameters: [
                'name' => new QueryParameter(description: 'Filter our friends by name'),
                'Request-ID' => new HeaderParameter(description: 'A unique request identifier') // keys are case insensitive
            ]
        )
    ]
)]
class Friend
{
    // ...
}
```

### Using Filters with DateTime Properties

When working with `DateTime` or `DateTimeImmutable` properties, the system might default to exact
matching. To enable date comparison operators (`gt`, `gte`, `lt`, `lte`), use `ComparisonFilter`
wrapping `ExactFilter`:

```php
<?php
// api/src/Entity/Event.php
namespace App\Entity;

use ApiPlatform\Doctrine\Orm\Filter\ComparisonFilter;
use ApiPlatform\Doctrine\Orm\Filter\ExactFilter;
use ApiPlatform\Metadata\ApiResource;
use ApiPlatform\Metadata\GetCollection;
use ApiPlatform\Metadata\QueryParameter;

#[ApiResource(operations: [
    new GetCollection(
        parameters: [
            'startDate' => new QueryParameter(
                filter: new ComparisonFilter(new ExactFilter()),
                property: 'startDate',
            ),
            'endDate' => new QueryParameter(
                filter: new ComparisonFilter(new ExactFilter()),
                property: 'endDate',
            ),
        ]
    )
])]
class Event
{
    // ...
}
```

This configuration allows clients to filter events by date ranges using queries like:

- `/events?startDate[gte]=2023-01-01` — events starting on or after January 1st 2023
- `/events?endDate[lt]=2023-12-31` — events ending before December 31st 2023
- `/events?startDate[gte]=2023-01-01&endDate[lte]=2023-12-31` — events within a date range

> [!NOTE] This is a plain comparison, distinct from [`DateFilter`](doctrine-filters.md#date-filter):
> it does not provide per-property `null` management, tolerant handling of invalid or empty values,
> or the `before`/`after` versus `strictly_before`/`strictly_after` vocabulary. Use `DateFilter`
> when you need those behaviors.

### Declaring Parameters on Properties

You can also declare parameters directly on entity properties using `#[QueryParameter]` or
`#[HeaderParameter]` attributes. This keeps your parameter definition close to the property it
affects:

```php
<?php
// api/src/Entity/Book.php
namespace App\Entity;

use ApiPlatform\Doctrine\Orm\Filter\PartialSearchFilter;
use ApiPlatform\Metadata\ApiResource;
use ApiPlatform\Metadata\Get;
use ApiPlatform\Metadata\GetCollection;
use ApiPlatform\Metadata\HeaderParameter;
use ApiPlatform\Metadata\Patch;
use ApiPlatform\Metadata\QueryParameter;

#[ApiResource(
    operations: [
        new GetCollection(),
        new Get(),
    ],
)]
class Book
{
    // Applies to all operations
    #[QueryParameter(key: 'search', filter: new PartialSearchFilter())]
    private string $title = '';

    // Operations can also be given by class name
    #[QueryParameter(key: 'author', filter: new PartialSearchFilter(), operations: [GetCollection::class])]
    public string $author = '';

    // Applies only to GetCollection
    #[QueryParameter(key: 'name', filter: new PartialSearchFilter(), operations: [new GetCollection()])]
    public string $name = '';

    // Error: Patch is not declared in the resource operations
    #[HeaderParameter(key: 'X-Authorization', operations: [new GetCollection(), new Patch()])]
    public string $authToken = '';
}
```

Parameters declared on properties are automatically applied to all operations on the resource. You
can restrict a parameter to specific operations using the `operations` argument.

A parameter declared on an operation takes precedence over a parameter with the same key declared on
a property:

```php
<?php
// api/src/Entity/Book.php
namespace App\Entity;

use ApiPlatform\Metadata\ApiResource;
use ApiPlatform\Metadata\Get;
use ApiPlatform\Metadata\GetCollection;
use ApiPlatform\Metadata\HeaderParameter;

#[ApiResource(
    operations: [
        // The header is optional on this operation only
        new GetCollection(parameters: ['X-Authorization' => new HeaderParameter(required: false)]),
        new Get(),
    ],
)]
class Book
{
    #[HeaderParameter(key: 'X-Authorization', required: true)]
    public string $authToken = '';
}
```

The restriction matches on the operation class, not on a single configured operation. If a resource
declares two `Get` operations with different URI templates, `operations: [new Get()]` applies the
parameter to both of them.

Every operation listed in `operations` must be declared on the resource, either in `operations` or
in `graphQlOperations`, otherwise an error is thrown.

### Filtering a Single Property

Most of the time, a parameter maps directly to a property on your resource. For example, a
`?name=Frodo` query parameter would filter for resources where the `name` property is "Frodo". This
behavior is often handled by built-in or custom filters that you link to the parameter.

For Hydra, you can map a query parameter to `hydra:freetextQuery` to indicate a general-purpose
search query.

```php
<?php
// api/src/Resource/Issue.php
use ApiPlatform\Metadata\ApiResource;
use ApiPlatform\Metadata\GetCollection;
use ApiPlatform\Metadata\QueryParameter;

#[ApiResource(operations: [
    new GetCollection(
        parameters: [
            'q' => new QueryParameter(property: 'hydra:freetextQuery', required: true)
        ]
    )
])]
class Issue {}
```

This will generate the following Hydra `IriTemplateMapping`:

```json
{
    "@context": "http://www.w3.org/ns/hydra/context.jsonld",
    "@type": "IriTemplate",
    "template": "http://api.example.com/issues{?q}",
    "variableRepresentation": "BasicRepresentation",
    "mapping": [
        {
            "@type": "IriTemplateMapping",
            "variable": "q",
            "property": "hydra:freetextQuery",
            "required": true
        }
    ]
}
```

### Filtering Multiple Properties with `:property`

Sometimes you need a generic filter that can operate on multiple properties. You can achieve this by
using the `:property` placeholder in the parameter's `key`.

```php
<?php
// api/src/Resource/Book.php
use ApiPlatform\Doctrine\Orm\Filter\SearchFilter;
use ApiPlatform\Metadata\ApiResource;
use ApiPlatform\Metadata\GetCollection;
use ApiPlatform\Metadata\QueryParameter;

#[ApiResource(operations: [
    new GetCollection(
        parameters: [
            'search[:property]' => new QueryParameter(
                filter: 'api_platform.doctrine.orm.search_filter.instance'
            )
        ]
    )
])]
class Book
{
    // ...
}
```

This configuration creates a dynamic parameter. API clients can now filter on any of the properties
configured in the `SearchFilter` (in this case, `title` and `description`) by using a URL like
`/books?search[title]=Ring` or `/books?search[description]=journey`.

When using the `:property` placeholder, API Platform automatically creates as many parameters as
there are properties. Each filter will be called by each detected parameter:

```php
public function apply(QueryBuilder $queryBuilder, QueryNameGeneratorInterface $queryNameGenerator, string $resourceClass, ?Operation $operation = null, array $context = []): void
{
    $parameter = $context['parameter'] ?? null;
    dump(key: $parameter->getKey(), value: $parameter->getValue());
    // shows key: search[title], value: Ring
}
```

> [!NOTE] We are using `api_platform.doctrine.orm.search_filter.instance` (exists also for ODM).
> Indeed this is a special instance of the search filter where `properties` can be changed during
> runtime. This is considered as "legacy filter" below, in API Platform 4.0 we'll recommend to
> create a custom filter or to use the `PartialSearchFilter`.

### Restricting Properties with `:property` Placeholders

Filters that work on a per-parameter basis can also use the `:property` placeholder and use the
parameter's `properties` configuration:

```php
<?php
// api/src/Resource/Book.php
#[ApiResource(operations: [
    new GetCollection(
        parameters: [
            // This WILL restrict to only title and author properties
            'search[:property]' => new QueryParameter(
                properties: ['title', 'author'], // Only these properties get parameters created, defaults to all properties
                filter: new PartialSearchFilter()
            )
        ]
    )
])]
class Book {
    // ...
}
```

This will create 2 parameters: `search[title]` and `search[author]`, here is an example of the
associated filter for Doctrine ORM:

```php
<?php
// src/Filter/PartialSearchFilter.php
use ApiPlatform\Doctrine\Orm\Filter\FilterInterface;
use ApiPlatform\Doctrine\Orm\Util\QueryNameGeneratorInterface;
use ApiPlatform\Metadata\Operation;
use Doctrine\ORM\QueryBuilder;

final class PartialSearchFilter implements FilterInterface
{
    public function apply(QueryBuilder $queryBuilder, QueryNameGeneratorInterface $queryNameGenerator, string $resourceClass, ?Operation $operation = null, array $context = []): void
    {
        $parameter = $context['parameter'];
        $value = $parameter->getValue();

        // Get the property for this specific parameter
        $property = $parameter->getProperty();
        $alias = $queryBuilder->getRootAliases()[0];
        $field = $alias.'.'.$property;

        $parameterName = $queryNameGenerator->generateParameterName($property);

        $queryBuilder
            ->andWhere($queryBuilder->expr()->like('LOWER('.$field.')', ':'.$parameterName))
            ->setParameter($parameterName, '%'.strtolower($value).'%');
    }
}
```

**How it works:**

1. API Platform creates individual parameters: `search[title]` and `search[author]` only
2. URLs like `/books?search[description]=foo` are ignored (no parameter exists)
3. Each parameter calls the filter with its specific property via `$parameter->getProperty()`
4. The filter processes only that one property

This approach is recommended for new filters as it's more flexible and allows true property
restriction via the parameter configuration.

> [!NOTE] Invalid values are usually ignored by our filters, use [validation](#parameter-validation)
> to trigger errors for wrong parameter values.

## OpenAPI and JSON Schema

You have full control over how your parameters are documented in OpenAPI.

### Customizing the OpenAPI Parameter

You can pass a fully configured `ApiPlatform\OpenApi\Model\Parameter` object to the `openApi`
property of your parameter attribute. This gives you total control over the generated documentation.

```php
<?php
// api/src/Resource/User.php
use ApiPlatform\Metadata\ApiResource;
use ApiPlatform\Metadata\GetCollection;
use ApiPlatform\Metadata\QueryParameter;
use ApiPlatform\OpenApi\Model\Parameter as OpenApiParameter;

#[ApiResource(operations: [
    new GetCollection(
        uriTemplate: '/users/validate_openapi',
        parameters: [
            'enum' => new QueryParameter(
                schema: ['enum' => ['a', 'b'], 'uniqueItems' => true],
                castToArray: true,
                openApi: new OpenApiParameter(name: 'enum', in: 'query', style: 'deepObject')
            )
        ]
    )
])]
class User {}
```

### Using JSON Schema and Type Casting

The `schema` property allows you to define validation rules using JSON Schema keywords. This is
useful for simple validation like ranges, patterns, or enumerations.

When you define a `schema`, API Platform can often infer the native PHP type of the parameter. For
instance, `['type' => 'boolean']` implies a boolean. If you want to ensure the incoming string value
(e.g., "true", "0") is cast to its actual native type before validation and filtering, set
`castToNativeType` to `true`.

```php
<?php
// api/src/Resource/Setting.php
use ApiPlatform\Metadata\ApiResource;
use ApiPlatform\Metadata\GetCollection;
use ApiPlatform\Metadata\QueryParameter;

#[ApiResource(operations: [
    new GetCollection(
        uriTemplate: '/settings',
        parameters: [
            'isEnabled' => new QueryParameter(
                schema: ['type' => 'boolean'],
                castToNativeType: true
            )
        ]
    )
])]
class Setting {}
```

If you need a custom validation function use the `castFn` property of the `Parameter` class.

## Parameter Validation

You can enforce validation rules on your parameters using the `required` property or by attaching
Symfony Validator constraints.

```php
<?php
// api/src/Resource/User.php
use ApiPlatform\Metadata\ApiResource;
use ApiPlatform\Metadata\GetCollection;
use ApiPlatform\Metadata\QueryParameter;
use ApiPlatform\Metadata\ScalarHeaderParameter;
use Symfony\Component\Validator\Constraints as Assert;

#[ApiResource(operations: [
    new GetCollection(
        uriTemplate: '/users/validate',
        parameters: [
            'country' => new QueryParameter(
                description: 'Filter by country code.',
                constraints: [new Assert\Country()]
            ),
            'X-Request-ID' => new ScalarHeaderParameter(
                description: 'A unique request identifier.',
                required: true,
                constraints: [new Assert\Uuid()]
            )
        ]
    )
])]
class User {}
```

> [!NOTE] When `castToNativeType` is enabled, API Platform infers type validation from the JSON
> Schema.

A `HeaderParameter` value is typed `string|list<string>` because a header can be repeated, so
constraints receive an array. Use `ScalarHeaderParameter` (available since API Platform 5.1) to
validate a single string value, or pass a `schema` or a `nativeType` yourself.

The `ApiPlatform\Validator\Util\ParameterValidationConstraints` trait can be used to automatically
infer validation constraints from the JSON Schema and OpenAPI definitions of a parameter.

Here is the list of validation constraints that are automatically inferred from the JSON Schema and
OpenAPI definitions of a parameter.

### From OpenAPI Definition

- **`allowEmptyValue`**: If set to `false`, a `Symfony\Component\Validator\Constraints\NotBlank`
  constraint is added.

### From JSON Schema (`schema` property)

- **`minimum`** / **`maximum`**:
    - If both are set, a `Symfony\Component\Validator\Constraints\Range` constraint is added.
    - If only `minimum` is set, a `Symfony\Component\Validator\Constraints\GreaterThanOrEqual`
      constraint is added.
    - If only `maximum` is set, a `Symfony\Component\Validator\Constraints\LessThanOrEqual`
      constraint is added.
- **`exclusiveMinimum`** / **`exclusiveMaximum`**:
    - If `exclusiveMinimum` is used, it becomes a
      `Symfony\Component\Validator\Constraints\GreaterThan` constraint.
    - If `exclusiveMaximum` is used, it becomes a `Symfony\Component\Validator\Constraints\LessThan`
      constraint.
- **`pattern`**: Becomes a `Symfony\Component\Validator\Constraints\Regex` constraint.
- **`minLength`** / **`maxLength`**: Becomes a `Symfony\Component\Validator\Constraints\Length`
  constraint.
- **`multipleOf`**: Becomes a `Symfony\Component\Validator\Constraints\DivisibleBy` constraint.
- **`enum`**: Becomes a `Symfony\Component\Validator\Constraints\Choice` constraint with the
  specified values.
- **`minItems`** / **`maxItems`**: Becomes a `Symfony\Component\Validator\Constraints\Count`
  constraint (for arrays).
- **`uniqueItems`**: If `true`, becomes a `Symfony\Component\Validator\Constraints\Unique`
  constraint (for arrays).
- **`type`**:
    - If set to `'array'`, a `Symfony\Component\Validator\Constraints\Type('array')` constraint is
      added.
    - If `castToNativeType` is also `true`, the schema `type` will add a
      `Symfony\Component\Validator\Constraints\Type` constraint for `'boolean'`, `'integer'`, and
      `'number'` (as `float`).

### From the Parameter's `required` Property

- **`required`**: If set to `true`, a `Symfony\Component\Validator\Constraints\NotNull` constraint
  is added.

### Strict Parameter Validation

By default, API Platform allows clients to send extra query parameters that are not defined in the
operation's `parameters`. To enforce a stricter contract, you can set
`strictQueryParameterValidation` to `true` on an operation. If an unsupported parameter is sent, API
Platform will return a 400 Bad Request error.

```php
<?php
// api/src/Resource/StrictParameters.php
use ApiPlatform\Metadata\ApiResource;
use ApiPlatform\Metadata\Get;
use ApiPlatform\Metadata\QueryParameter;

#[ApiResource(operations: [
    new Get(
        uriTemplate: 'strict_query_parameters',
        strictQueryParameterValidation: true,
        parameters: [
            'foo' => new QueryParameter(),
        ]
    )
])]
class StrictParameters {}
```

With this configuration, a request to `/strict_query_parameters?bar=test` will fail with a 400 error
because `bar` is not a supported parameter.

### Property filter

> [!NOTE] We strongly recommend using [Vulcain](https://vulcain.rocks) instead of this filter.
> Vulcain is faster, allows a better hit rate, and is supported out of the box in the API Platform
> Symfony variant. [!NOTE] When unsing JSON:API check out the
> [specific SparseFieldset and Sort filters](./content-negotiation/#jsonapi-sparse-fieldset-and-sort-parameters)

The property filter adds the possibility to select the properties to serialize (sparse fieldsets).

Syntax: `?properties[]=<property>&properties[<relation>][]=<property>`

You can add as many properties as you need.

Enable the filter:

```php
<?php
// api/src/Entity/Book.php
namespace App\Entity;

use ApiPlatform\Metadata\ApiFilter;
use ApiPlatform\Metadata\ApiResource;
use ApiPlatform\Serializer\Filter\PropertyFilter;

#[ApiResource(
    parameters: ['properties' => new QueryParameter(filter: PropertyFilter::class)]
)]
class Book
{
    // ...
}
```

Three arguments are available to configure the filter:

- `parameterName` is the query parameter name (default `properties`)
- `overrideDefaultProperties` allows to override the default serialization properties (default
  `false`)
- `whitelist` properties whitelist to avoid uncontrolled data exposure (default `null` to allow all
  properties)

Given that the collection endpoint is `/books`, you can filter the serialization properties with the
following query: `/books?properties[]=title&properties[]=author`. If you want to include some
properties of the nested "author" document, use:
`/books?properties[]=title&properties[author][]=name`.

## Parameter Providers

Parameter Providers are powerful services that can inspect, transform, or provide values for
parameters. They can even modify the current `Operation` metadata on the fly. A provider is a class
that implements `ApiPlatform\State\ParameterProviderInterface`.

Some filters set their own provider, for instance `IriFilter` uses `IriConverterParameterProvider`.
When a `provider` is declared on the parameter, it is used instead.

### `IriConverterParameterProvider`

This built-in provider takes an IRI string (e.g., `/users/1`) and converts it into the corresponding
Doctrine entity object. It supports both single IRIs and arrays of IRIs.

```php
<?php
// api/src/Resource/WithParameter.php
use ApiPlatform\Metadata\ApiResource;
use ApiPlatform\Metadata\Get;
use ApiPlatform\Metadata\Operation;
use ApiPlatform\Metadata\QueryParameter;
use ApiPlatform\State\ParameterProvider\IriConverterParameterProvider;

#[ApiResource(operations: [
    new Get(
        uriTemplate: '/with_parameters_iris',
        parameters: [
            'dummy' => new QueryParameter(provider: IriConverterParameterProvider::class),
            'related' => new QueryParameter(
                provider: IriConverterParameterProvider::class,
                extraProperties: ['fetch_data' => true] // Forces fetching the entity data
            ),
        ],
        provider: [self::class, 'provideDummyFromParameter'],
    )
])]
class WithParameter
{
    public static function provideDummyFromParameter(Operation $operation, array $uriVariables = [], array $context = []): object|array
    {
        // The value has been transformed from an IRI to an entity by the provider.
        $dummy = $operation->getParameters()->get('dummy')->getValue();

        // If multiple IRIs were provided as an array, this will be an array of entities
        $related = $operation->getParameters()->get('related')->getValue();

        return $dummy;
    }
}
```

#### Configuration Options

The `IriConverterParameterProvider` supports the following options in `extraProperties`:

- **`fetch_data`**: Boolean (default: `false`) - When `true`, forces the IRI converter to fetch the
  actual entity data instead of just creating a reference.
- **`throw_invalid_argument`**: Boolean (default: `false`) - When `true`, propagate invalid IRI
  exceptions instead of logging them. With the default Symfony exception mapping, this returns
  HTTP 400. This applies to both single IRIs and arrays.
- **`throw_not_found`**: Boolean (default: `false`) - When `true`, propagate exceptions for
  resources that cannot be found. Use `fetch_data: true` when the converter must check that the
  resource exists.

For example, to reject malformed IRIs in an `IriFilter` parameter:

```php
use ApiPlatform\Doctrine\Orm\Filter\IriFilter;
use ApiPlatform\Metadata\QueryParameter;

new QueryParameter(
    filter: new IriFilter(),
    extraProperties: ['throw_invalid_argument' => true],
)
```

### `ReadLinkParameterProvider`

Security on `Link` is always enabled since API Platform 5.0; the previous `enable_link_security`
flag has been removed and no longer needs to be configured.

This provider fetches a linked resource from a given identifier. This is useful when you need to
load a related entity to use later, for example in your own state provider. When you have an API
resource with a custom `uriTemplate` that includes parameters, the `ReadLinkParameterProvider` can
automatically resolve the linked resource using the operation's URI template. This is particularly
useful for nested resources or when you need to load a parent resource based on URI variables.

```php
<?php
// api/src/Resource/WithParameter.php
use ApiPlatform\Metadata\ApiResource;
use ApiPlatform\Metadata\Get;
use ApiPlatform\Metadata\Link;
use ApiPlatform\Metadata\Operation;
use ApiPlatform\Metadata\QueryParameter;
use ApiPlatform\State\ParameterProvider\ReadLinkParameterProvider;
use App\Entity\Dummy;

#[Get(
    uriTemplate: 'with_parameters/{id}{._format}',
    uriVariables: [
        'id' => new Link(schema: ['type' => 'string', 'format' => 'uuid'], property: 'id'),
    ],
    parameters: [
        'dummy' => new QueryParameter(
            provider: ReadLinkParameterProvider::class,
            extraProperties: [
                'resource_class' => Dummy::class,
                'uri_template' => '/dummies/{id}' // Optional: specify the template for the linked resource
            ]
        )
    ],
    provider: [self::class, 'provideDummyFromParameter'],
)]
class WithParameter
{
    public static function provideDummyFromParameter(Operation $operation, array $uriVariables = [], array $context = []): object|array
    {
        // The dummy parameter has been resolved to the actual Dummy entity
        // based on the parameter value and the specified uri_template
        return $operation->getParameters()->get('dummy')->getValue();
    }
}
```

The provider will:

- Take the parameter value (e.g., a UUID or identifier)
- Use the `resource_class` to determine which resource to load
- Optionally use the `uri_template` from `extraProperties` to construct the proper operation for
  loading the resource
- Return the loaded entity, making it available in your state provider

#### ReadLinkParameterProvider Configuration Options

You can control the behavior of `ReadLinkParameterProvider` with these `extraProperties`:

- **`resource_class`**: The class of the resource to load
- **`uri_template`**: Optional URI template for the linked resource operation
- **`uri_variable`**: Name of the URI variable to use when building URI variables array
- **`throw_not_found`**: Boolean (default: `true`) - Whether to throw `NotFoundHttpException` when
  resource is not found

```php
'dummy' => new QueryParameter(
    provider: ReadLinkParameterProvider::class,
    extraProperties: [
        'resource_class' => Dummy::class,
        'throw_not_found' => false, // Won't throw NotFoundHttpException if resource is missing
        'uri_variable' => 'customId' // Use 'customId' as the URI variable name
    ]
)
```

### Array Support

Both `IriConverterParameterProvider` and `ReadLinkParameterProvider` support processing arrays of
values. When you pass an array of identifiers or IRIs, they will return an array of resolved
entities:

```php
// For IRI converter: ?related[]=/dummies/1&related[]=/dummies/2
// For ReadLink provider: ?dummies[]=uuid1&dummies[]=uuid2
'items' => new QueryParameter(
    provider: ReadLinkParameterProvider::class,
    extraProperties: ['resource_class' => Dummy::class]
)
```

### Creating a Custom Parameter Provider

You can create your own providers to implement any custom logic. A provider must implement
`ParameterProviderInterface`. Parameters are immutable and shared across requests, so the `provide`
method never modifies the parameter it receives. Since API Platform 5.1, it returns
`Operation|Parameter|null`:

- a new `Parameter` (`return $parameter->withValue($value);`) to change only the parameter's value,
- a modified `Operation` (for example holding a replaced parameter) to alter the request handling
  flow,
- `null` to leave everything unchanged.

Calling `Parameter::setValue()` is deprecated and will be removed in 6.0.

For instance, a provider could add serialization groups to the normalization context based on a
query parameter:

```php
<?php
// src/State/DynamicGroupProvider.php
namespace App\State;

use ApiPlatform\Metadata\Operation;
use ApiPlatform\Metadata\Parameter;
use ApiPlatform\State\ParameterProviderInterface;
use Symfony\Component\Serializer\Normalizer\AbstractNormalizer;

final class DynamicGroupProvider implements ParameterProviderInterface
{
    public function provide(Parameter $parameter, array $parameters = [], array $context = []): Operation|Parameter|null
    {
        $operation = $context['operation'] ?? null;
        if (!$operation) {
            return null;
        }

        $value = $parameter->getValue();
        if ('extended' === $value) {
            $context = $operation->getNormalizationContext();
            $context[AbstractNormalizer::GROUPS][] = 'extended_read';
            return $operation->withNormalizationContext($context);
        }

        return $operation;
    }
}
```

A provider that only transforms the value returns the new parameter:

```php
<?php
// src/State/TrimProvider.php
namespace App\State;

use ApiPlatform\Metadata\Operation;
use ApiPlatform\Metadata\Parameter;
use ApiPlatform\State\ParameterProviderInterface;

final class TrimProvider implements ParameterProviderInterface
{
    public function provide(Parameter $parameter, array $parameters = [], array $context = []): Operation|Parameter|null
    {
        $value = $parameter->getValue();

        return is_string($value) ? $parameter->withValue(trim($value)) : null;
    }
}
```

### Changing how to parse Query / Header Parameters

We use our own algorithm to parse a request's query, if you want to do the parsing of `QUERY_STRING`
yourself, set `_api_query_parameters` in the Request attributes
(`$request->attributes->set('_api_query_parameters', [])`) yourself. By default we use Symfony's
`$request->headers->all()`, you can also set `_api_header_parameters` if you want to parse them
yourself.

## Creating Custom Filters

For data-provider-specific filtering (e.g., Doctrine ORM), the recommended way to create a filter is
to implement the corresponding `FilterInterface`.

For Doctrine ORM, your filter should implement `ApiPlatform\Doctrine\Orm\Filter\FilterInterface`:

```php
<?php
// src/Filter/RegexpFilter.php
namespace App\Filter;

use ApiPlatform\Doctrine\Orm\Filter\FilterInterface;
use ApiPlatform\Doctrine\Orm\Util\QueryNameGeneratorInterface;
use ApiPlatform\Metadata\Operation;
use ApiPlatform\State\ParameterNotFound;
use Doctrine\ORM\QueryBuilder;

final class RegexpFilter implements FilterInterface
{
    public function apply(QueryBuilder $queryBuilder, QueryNameGeneratorInterface $queryNameGenerator, string $resourceClass, ?Operation $operation = null, array $context = []): void
    {
        $parameter = $context['parameter'] ?? null;
        $value = $parameter?->getValue();

        // The parameter may not be present.
        // It's recommended to add validation (e.g., `required: true`) on the Parameter attribute
        // if the filter logic depends on the value.
        if ($value instanceof ParameterNotFound) {
            return;
        }

        $alias = $queryBuilder->getRootAliases()[0];
        $parameterName = $queryNameGenerator->generateParameterName('regexp_name');

        // Access the parameter's property or use the parameter key as fallback
        $property = $parameter->getProperty() ?? $parameter->getKey() ?? 'name';

        // You can also access filter context if the parameter provides it
        $filterContext = $parameter->getFilterContext() ?? null;

        $queryBuilder
            ->andWhere(sprintf('REGEXP(%s.%s, :%s) = 1', $alias, $property, $parameterName))
            ->setParameter($parameterName, $value);
    }

    // For BC, this function is not useful anymore when documentation occurs on the Parameter
    public function getDescription(): array {
        return [];
    }
}
```

You can then instantiate this filter directly in your `QueryParameter`:

```php
<?php
// api/src/Entity/User.php
use ApiPlatform\Metadata\ApiResource;
use ApiPlatform\Metadata\GetCollection;
use ApiPlatform\Metadata\QueryParameter;
use App\Filter\RegexpFilter;

#[ApiResource(operations: [
    new GetCollection(
        parameters: [
            'regexp_name' => new QueryParameter(filter: new RegexpFilter())
        ]
    )
])]
class User {}
```

> [!NOTE] A `filter` is either an instanceof `FilterInterface` or a string referencing a filter
> service.

## Parameter Attribute Reference

| Property           | Description                                                                                                             |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------- |
| `key`              | The name of the parameter (e.g., `name`, `order`).                                                                      |
| `filter`           | The filter service or instance that processes the parameter's value.                                                    |
| `provider`         | A service that transforms the parameter's value before it's used.                                                       |
| `description`      | A description for the API documentation.                                                                                |
| `property`         | The resource property this parameter is mapped to.                                                                      |
| `required`         | Whether the parameter is required.                                                                                      |
| `constraints`      | Symfony Validator constraints to apply to the value.                                                                    |
| `schema`           | A JSON Schema for validation and documentation.                                                                         |
| `castToArray`      | Casts the parameter value to an array. Useful for query parameters like `foo[]=1&foo[]=2`. Defaults to `true`.          |
| `castToNativeType` | Casts the parameter value to its native PHP type based on the `schema`.                                                 |
| `openApi`          | Customize OpenAPI documentation or hide the parameter (`false`).                                                        |
| `hydra`            | Hide the parameter from Hydra documentation (`false`).                                                                  |
| `operations`       | On a property-level parameter, the operation classes the parameter applies to. Applies to every operation when not set. |
| `security`         | A [Symfony expression](https://symfony.com/doc/current/security/expressions.html) to control access to the parameter.   |

## Parameter Security

You can secure individual parameters using Symfony expression language. When a security expression
evaluates to `false`, a context appropriate `AccessDeniedException` will be thrown.

```php
<?php
// api/src/Resource/SecureResource.php
use ApiPlatform\Metadata\ApiResource;
use ApiPlatform\Metadata\GetCollection;
use ApiPlatform\Metadata\HeaderParameter;
use ApiPlatform\Metadata\QueryParameter;

#[ApiResource(operations: [
    new GetCollection(
        uriTemplate: '/secure_resources',
        parameters: [
            'name' => new QueryParameter(
                security: 'is_granted("ROLE_ADMIN")'
            ),
            'auth' => new HeaderParameter(
                security: '"secured" == auth',
                description: 'Only accessible when auth header equals "secured"'
            ),
            'secret' => new QueryParameter(
                security: '"secured" == secret',
                description: 'Only accessible when secret parameter equals "secured"'
            )
        ]
    )
])]
class SecureResource
{
    // ...
}
```

In the security expressions, you have access to:

- Parameter values by their key name (e.g., `auth`, `secret`)
- Standard security functions like `is_granted()`
- The current user via `user`
- Request object via `request`
