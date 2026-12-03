# Doctrine ORM and MongoDB ODM Filters

## Introduction

For further documentation on filters (including for Eloquent and Elasticsearch), please see the
[Filters documentation](filters.md).

> [!WARNING] For maximum flexibility and to ensure future compatibility, it is strongly recommended
> to configure your filters via the parameters attribute using `QueryParameter`. The legacy method
> using the `ApiFilter` attribute is not recommended.

The modern way to declare filters is to associate them directly with an operation's parameters. This
allows for more precise control over the exposed properties.

Here is the recommended approach to apply a `PartialSearchFilter` only to the title and author
properties of a Book resource.

```php
<?php
// api/src/Resource/Book.php

#[ApiResource(operations: [
    new GetCollection(
        parameters: [
            // This WILL restrict to only title and author properties
            'search[:property]' => new QueryParameter(
                properties: ['title', 'author'], // Only these properties get parameters created
                filter: new PartialSearchFilter()
            )
        ]
    )
])]
class Book {
    // ...
}
```

> [!TIP] This filter can be also defined directly on a specific operation like
> `#[GetCollection(...)])` for finer control, like the following code:

```php
<?php
// api/src/Resource/Book.php
#[GetCollection(
    parameters: [
        // This WILL restrict to only title and author properties
        'search[:property]' => new QueryParameter(
            properties: ['title', 'author'], // Only these properties get parameters created
            filter: new PartialSearchFilter()
        )
    ]
)]
class Book {
    // ...
}
```

## Basic Knowledge

Filters are services (see the section on
[custom filters](../core/filters.md#creating-custom-filters)), the can be linked to an API Platform
Operation through [parameters](./filters.md):

For example, having a filter service declaration in `services.yaml`:

```yaml
# api/config/filters.yaml
services:
    offer.date_filter:
        parent: "api_platform.doctrine.orm.date_filter"
        arguments: [{ dateProperty: ~ }]
        tags: ["api_platform.filter"]
```

We're linking the filter `offer.date_filter` with the resource like this:

```php
<?php
// api/src/Entity/Offer.php
namespace App\Entity;

use ApiPlatform\Metadata\ApiResource;

#[GetCollection(parameters: ['date' => new QueryParameter(filter: 'offer.date_filter')])]
class Offer
{
    // ...
}
```

> [!WARNING] Its discouraged to use a filter with properties in the dependency injection as it may
> conflict with how `QueryParameter` works. We recommend to use a per-parameter filter or to use the
> :property placeholder with a defined `filterContext` specifying your strategy for a given set of
> parameters.

Since API platform 4.2 we're allowing singleton objects, indeed a filter now acts on a single
parameter associated with a single scalar value (or a list). You may use the
[`:property` placeholder](./filters.md#filtering-multiple-properties-with-property))

```php
<?php
// api/src/ApiResource/Offer.php
namespace App\ApiResource;

#[GetCollection(
    parameters: [
        'createdAt' => new QueryParameter(
            filter: new DateFilter(),
        ),
    ],
)]
class Offer
{
    // ...
}
```

For MongoDB ODM, all the filters are in the namespace `ApiPlatform\Doctrine\Odm\Filter`. The filter
services all begin with `api_platform.doctrine_mongodb.odm`.

## Search Filter

> [!WARNING] The SearchFilter is a multi-type filter that may have inconsistencies (e.g., you can
> search a partial date with LIKE). We recommend using type-specific filters such as `ExactFilter`,
> `PartialSearchFilter`, `ComparisonFilter`, or `IriFilter` instead. See the
> [migration guide](#migrating-from-apifilter-to-queryparameter).

### Built-in Search Filters since API Platform >= 4.2

To add some search filters, choose over this new list:

- [SortFilter](#sort-filter) (sort a collection by a property; supports nested properties via dot
  notation)
- [IriFilter](#iri-filter) (filter on IRIs; supports nested associations via dot notation)
- [ExactFilter](#exact-filter) (filter with exact value; supports nested properties via dot
  notation)
- [PartialSearchFilter](#partial-search-filter) (filter using a `LIKE %value%`; supports nested
  properties via dot notation)
- [StartSearchFilter](#start-search-filter) (filter using a `LIKE value%`; supports nested
  properties via dot notation)
- [EndSearchFilter](#end-search-filter) (filter using a `LIKE %value`; supports nested properties
  via dot notation)
- [WordStartSearchFilter](#word-start-search-filter) (filter on a word boundary prefix, matching
  fields containing a word that starts with the value; supports nested properties via dot notation)
- [ComparisonFilter](#comparison-filter) (filter with comparison operators `gt`, `gte`, `lt`, `lte`,
  `ne`; replaces `NumericFilter` and `RangeFilter` — it is not a replacement for `DateFilter`, which
  is kept)
- [FreeTextQueryFilter](#free-text-query-filter) (allows you to apply multiple filters to multiple
  properties of a resource at the same time, using a single parameter in the URL)
- [OrFilter](#or-filter) (apply a filter using `orWhere` instead of `andWhere`)
- [ChainFilter](#chain-filter) (compose several filters on a single parameter key, each
  self-selecting by value shape)

### SearchFilter

If Doctrine ORM or MongoDB ODM support is enabled, using the search filter service requires you to
registering a filter service in the `api/config/services.yaml` file and adding an attribute to your
resource configuration:

```yaml
app_search_filter_via_parameter:
    parent: "api_platform.doctrine.orm.search_filter"
    arguments: [{ "id": "exact", "price": "exact", "description": "partial" }] # Declare strategies for each property
    tags: [{ name: "api_platform.filter", id: "app_search_filter_via_parameter" }]
```

The search filter supports `exact`, `partial`, `start`, `end`, and `word_start` matching strategies:

- `partial` strategy uses `LIKE %text%` to search for fields that contain `text`.
- `start` strategy uses `LIKE text%` to search for fields that start with `text`.
- `end` strategy uses `LIKE %text` to search for fields that end with `text`.
- `word_start` strategy uses `LIKE text% OR LIKE % text%` to search for fields that contain words
  starting with `text`.

Prepend the letter `i` to the filter if you want it to be case insensitive. For example `ipartial`
or `iexact`. Note that this will use the `LOWER` function and will impact performance
[as described in the performance documentation](./performance#search-filter).

Case insensitivity may already be enforced at the database level depending on the
[collation](https://en.wikipedia.org/wiki/Collation) used. If you are using MySQL, note that the
commonly used `utf8_unicode_ci` collation (and its sibling `utf8mb4_unicode_ci`) are already
case-insensitive, as indicated by the `_ci` part in their names.

Note: Search filters with the `exact` strategy can have multiple values for the same property (in
this case the condition will be similar to a SQL IN clause).

Syntax: `?property[]=foo&property[]=bar`

In the following example, we will see how to allow the filtering of e-commerce offers (a list):

```php
<?php
// api/src/Entity/Offer.php
namespace App\Entity;

use ApiPlatform\Metadata\ApiResource;
use ApiPlatform\Metadata\ApiFilter;
use ApiPlatform\Doctrine\Orm\Filter\SearchFilter;

#[GetCollection(
    parameters: [
        new QueryParameter(
            filter: 'app_search_filter_via_parameter', // the previously declared filter
            properties: ['id', 'price', 'description'],
        )
    ]
)]
class Offer
{
    // ...
}
```

`http://localhost:8000/api/offers?price=10` will return all offers with a price being exactly `10`.
`http://localhost:8000/api/offers?description=shirt` will return all offers with a description
containing the word "shirt".

Filters can be combined: `http://localhost:8000/api/offers?price=10&description=shirt`

## Iri Filter

The IRI filter allows filtering a resource using IRIs.

Syntax: `?property=value`

The value can take any
[IRI (Internationalized Resource Identifier)](https://en.wikipedia.org/wiki/Internationalized_Resource_Identifier).

This filter can be used on the ApiResource attribute or in the operation attribute, for e.g., the
`#GetCollection()` attribute:

```php
// api/src/ApiResource/Chicken.php

#[GetCollection(
    parameters: [
        'chickenCoop' => new QueryParameter(filter: new IriFilter()),
    ],
)]
class Chicken
{
    //...
}
```

Given that the endpoint is `/chickens`, you can filter chickens by chicken coop with the following
query: `/chickens?chickenCoop=/chickenCoop/1`.

It will return all the chickens that live in chicken coop number 1.

`IriFilter` supports filtering through nested associations using dot notation in the `property`
argument. See [Filtering on Nested Properties](#filtering-on-nested-properties).

## Exact Filter

The exact filter allows filtering a resource using exact values.

Syntax: `?property=value`

The value can take any scalar value or array of values.

This filter can be used on the ApiResource attribute or in the operation attribute, for e.g., the
`#GetCollection()` attribute:

```php
// api/src/ApiResource/Chicken.php

#[GetCollection(
    parameters: [
        'name' => new QueryParameter(filter: new ExactFilter()),
    ],
)]
class Chicken
{
    //...
}
```

Given that the endpoint is `/chickens`, you can filter chickens by name with the following query:
`/chikens?name=Gertrude`.

It will return all the chickens that are exactly named _Gertrude_.

`ExactFilter` supports filtering on nested properties using dot notation in the `property` argument.
See [Filtering on Nested Properties](#filtering-on-nested-properties).

## Partial Search Filter

The partial search filter allows filtering a resource using partial values.

Syntax: `?property=value`

The value can take any scalar value or array of values.

This filter can be used on the ApiResource attribute or in the operation attribute, for e.g., the
`#GetCollection()` attribute:

```php
// api/src/ApiResource/Chicken.php

#[GetCollection(
    parameters: [
        'name' => new QueryParameter(filter: new PartialSearchFilter()),
    ],
)]
class Chicken
{
    //...
}
```

Given that the endpoint is `/chickens`, you can filter chickens by name with the following query:
`/chikens?name=tom`.

It will return all chickens where the name contains the substring _tom_.

> [!NOTE] This filter performs a case-insensitive search. It automatically normalizes both the input
> value and the stored data (for e.g., by converting them to lowercase) before making the
> comparison.

`PartialSearchFilter` supports searching on nested properties using dot notation in the `property`
argument. See [Filtering on Nested Properties](#filtering-on-nested-properties).

## Start Search Filter

The start search filter allows filtering a resource by the beginning of a string property.

Syntax: `?property=value`

The value can take any scalar value or array of values.

This filter can be used on the ApiResource attribute or in the operation attribute, for e.g., the
`#GetCollection()` attribute:

```php
// api/src/ApiResource/Chicken.php

#[GetCollection(
    parameters: [
        'name' => new QueryParameter(filter: new StartSearchFilter()),
    ],
)]
class Chicken
{
    //...
}
```

Given that the endpoint is `/chickens`, you can filter chickens by name with the following query:
`/chikens?name=Ger`.

It will return all chickens whose name starts with the substring _Ger_ (for e.g. "Gertrude").

> [!NOTE] The generated query and the default case sensitivity differ between Doctrine ORM and
> MongoDB ODM:
>
> - **Doctrine ORM** builds a `LOWER(field) LIKE LOWER('value%')` clause and is **case-insensitive
>   by default**. Pass `new StartSearchFilter(caseSensitive: true)` for a case-sensitive
>   `field LIKE 'value%'` match.
> - **MongoDB ODM** matches with a regular expression anchored at the start of the string (`^value`)
>   and is **case-sensitive by default**. Pass `new StartSearchFilter(caseSensitive: false)` to add
>   the case-insensitive `i` regex flag.

`StartSearchFilter` supports filtering on nested properties using dot notation in the `property`
argument. See [Filtering on Nested Properties](#filtering-on-nested-properties).

This filter replaces the `start` strategy of the deprecated `SearchFilter`
(`#[ApiFilter(SearchFilter::class, strategy: 'start')]`). See the
[migration guide](#migrating-from-apifilter-to-queryparameter).

> [!NOTE] A Laravel/Eloquent equivalent also exists:
> [`ApiPlatform\Laravel\Eloquent\Filter\StartSearchFilter`](../laravel/filters.md#text). It always
> generates a `LIKE 'value%'` clause (case sensitivity depends on your database collation) and does
> not support nested/relation properties.

## End Search Filter

The end search filter allows filtering a resource by the end of a string property.

Syntax: `?property=value`

The value can take any scalar value or array of values.

This filter can be used on the ApiResource attribute or in the operation attribute, for e.g., the
`#GetCollection()` attribute:

```php
// api/src/ApiResource/Chicken.php

#[GetCollection(
    parameters: [
        'name' => new QueryParameter(filter: new EndSearchFilter()),
    ],
)]
class Chicken
{
    //...
}
```

Given that the endpoint is `/chickens`, you can filter chickens by name with the following query:
`/chikens?name=trude`.

It will return all chickens whose name ends with the substring _trude_ (for e.g. "Gertrude").

> [!NOTE] The generated query and the default case sensitivity differ between Doctrine ORM and
> MongoDB ODM:
>
> - **Doctrine ORM** builds a `LOWER(field) LIKE LOWER('%value')` clause and is **case-insensitive
>   by default**. Pass `new EndSearchFilter(caseSensitive: true)` for a case-sensitive
>   `field LIKE '%value'` match.
> - **MongoDB ODM** matches with a regular expression anchored at the end of the string (`value$`)
>   and is **case-sensitive by default**. Pass `new EndSearchFilter(caseSensitive: false)` to add
>   the case-insensitive `i` regex flag.

`EndSearchFilter` supports filtering on nested properties using dot notation in the `property`
argument. See [Filtering on Nested Properties](#filtering-on-nested-properties).

This filter replaces the `end` strategy of the deprecated `SearchFilter`
(`#[ApiFilter(SearchFilter::class, strategy: 'end')]`). See the
[migration guide](#migrating-from-apifilter-to-queryparameter).

> [!NOTE] A Laravel/Eloquent equivalent also exists:
> [`ApiPlatform\Laravel\Eloquent\Filter\EndSearchFilter`](../laravel/filters.md#text). It always
> generates a `LIKE '%value'` clause (case sensitivity depends on your database collation) and does
> not support nested/relation properties.

## Word Start Search Filter

The word start search filter allows filtering a resource by fields that contain a word starting with
the given value, matching either the beginning of the string or a word boundary further inside it.

Syntax: `?property=value`

The value can take any scalar value or array of values.

This filter can be used on the ApiResource attribute or in the operation attribute, for e.g., the
`#GetCollection()` attribute:

```php
// api/src/ApiResource/Chicken.php

#[GetCollection(
    parameters: [
        'name' => new QueryParameter(filter: new WordStartSearchFilter()),
    ],
)]
class Chicken
{
    //...
}
```

Given that the endpoint is `/chickens`, you can filter chickens by name with the following query:
`/chikens?name=Coq`.

It matches "Coquette" (the value starts the string) and "Farm Coquette" (the value starts a word
that is not the first one), but not "Silkycoquette" (there, `coq` is inside the word
"silkycoquette", not at the start of a word).

> [!NOTE] The generated query, and the exact word-boundary semantics, differ between Doctrine ORM
> and MongoDB ODM:
>
> - **Doctrine ORM** builds `field LIKE 'value%' OR field LIKE '% value%'` (word boundaries are
>   recognized only on a literal ASCII space) and is **case-insensitive by default** (via
>   `LOWER()`). Pass `new WordStartSearchFilter(caseSensitive: true)` for a case-sensitive match.
> - **MongoDB ODM** matches with the regular expression `(^value|\svalue)` — the value at the start
>   of the string, or preceded by any whitespace character (space, tab, newline, not only a plain
>   space) — and is **case-sensitive by default**. Pass
>   `new WordStartSearchFilter(caseSensitive: false)` to add the case-insensitive `i` regex flag.

`WordStartSearchFilter` supports filtering on nested properties using dot notation in the `property`
argument. See [Filtering on Nested Properties](#filtering-on-nested-properties).

This filter replaces the `word_start` strategy of the deprecated `SearchFilter`
(`#[ApiFilter(SearchFilter::class, strategy: 'word_start')]`). See the
[migration guide](#migrating-from-apifilter-to-queryparameter).

> [!NOTE] There is no Laravel/Eloquent equivalent of `WordStartSearchFilter`: the Laravel package
> only ships `PartialSearchFilter`, `StartSearchFilter`, and `EndSearchFilter`.

## Free Text Query Filter

The free text query filter allows filtering allows you to apply a single filter across a list of
properties. Its primary role is to repeat a filter's logic for each specified field.

Syntax: `?property=value`

The value can take any scalar value or array of values.

This filter can be used on the ApiResource attribute or in the operation attribute, for e.g., the
`#GetCollection()` attribute:

```php
// api/src/ApiResource/Chicken.php

#[GetCollection(
    parameters: [
        'q' => new QueryParameter(
            filter: new FreeTextQueryFilter(new PartialSearchFilter()),
            properties: ['name', 'ean']
        ),
    ],
)]
class Chicken
{
    //...
}
```

Given that the endpoint is `/chickens`, you can filter chickens by name with the following query:
`/chikens?q=tom`.

**Result**:

This request will return all chickens where:

- the `name` is exactly "FR123456"
- **AND**
- the `ean` is exactly "FR123456".

For the `OR` option refer to the [OrFilter](#or-filter).

### Using a Different Filter per Property

The constructor also accepts an `array<string, FilterInterface>` map instead of a single shared
filter, so a single free-text parameter can apply a **different** filter strategy to each property.
This is available identically for Doctrine ORM and MongoDB ODM.

```php
// api/src/ApiResource/Book.php

#[GetCollection(
    parameters: [
        'q' => new QueryParameter(
            filter: new FreeTextQueryFilter([
                'title' => new PartialSearchFilter(),
                'isbn' => new ExactFilter(),
            ]),
        ),
    ],
)]
class Book
{
    //...
}
```

Given that the endpoint is `/books`, the query `/books?q=vin` will return all books where:

- the `title` contains the substring "vin"
- **AND**
- the `isbn` is exactly "vin".

As with the single-filter form, properties are combined with `AND` by default; wrap the whole
`FreeTextQueryFilter` in [`OrFilter`](#or-filter) to combine them with `OR` instead — this still
works when `filter` is a map, since `OrFilter` only changes how the outer `FreeTextQueryFilter` call
combines its results, not which per-property filter is used.

When `filter` is a map, the `properties` option is not required: it defaults to the map's keys
(`['title', 'isbn']` above). Pass `properties` explicitly only to restrict the search to a subset of
the map's keys.

> [!NOTE] A property listed in `properties` that has no matching entry in the `filter` map (and,
> symmetrically, a map entry not listed in `properties`) is silently skipped: no filtering criteria
> is added for it, it neither restricts nor is required by the resulting query.

## Or Filter

The or filter allows you to explicitly change the logical condition used by the filter it wraps. Its
sole purpose is to force a filter to combine its criteria with OR instead of the default AND.

It's the ideal tool for creating a search parameter that should find a match in any of the specified
fields, but not necessarily all of them.

Syntax: `?property=value`

The value can take any scalar value or array of values.

The `OrFilter` is a decorator: it is used by "wrapping" another, more specific filter (like for e.g.
`PartialSearchFilter` or `ExactFilter`).

The real power emerges when you combine these decorators. For instance, to create an "autocomplete"
feature that finds exact matches in one of several fields. Example of usage:

```php
// api/src/ApiResource/Chicken.php

#[GetCollection(
    parameters: [
        'autocomplete' => new QueryParameter(
            filter: new FreeTextQueryFilter(new OrFilter(new ExactFilter())),
            properties: ['name', 'ean']
        ),
    ],
)]
class Chicken
{
    //...
}
```

Given that the endpoint is `/chickens`, you can filter chickens by name with the following query:
`/chikens?autocomplete=tom`.

**Result**:

This request will return all chickens where:

- the `name` is exactly "FR123456"
- OR
- the `ean` is exactly "FR123456".

## Comparison Filter

The comparison filter is a decorator that wraps an equality filter (such as `ExactFilter`) and adds
comparison operators to it. It lets clients filter a collection using greater-than,
greater-than-or-equal, less-than, less-than-or-equal, and not-equal comparisons on any filterable
property.

Syntax: `?parameter[<gt|gte|lt|lte|ne>]=value`

Available operators:

| Operator | SQL equivalent | Description              |
| -------- | -------------- | ------------------------ |
| `gt`     | `>`            | Strictly greater than    |
| `gte`    | `>=`           | Greater than or equal to |
| `lt`     | `<`            | Strictly less than       |
| `lte`    | `<=`           | Less than or equal to    |
| `ne`     | `!=`           | Not equal to             |

`ComparisonFilter` is a decorator: it is applied by wrapping another filter. The canonical pairing
is with `ExactFilter` for standard properties, or with `UuidFilter` for UUID columns. It works for
Doctrine ORM (`ApiPlatform\Doctrine\Orm\Filter\ComparisonFilter`) and Doctrine MongoDB ODM
(`ApiPlatform\Doctrine\Odm\Filter\ComparisonFilter`).

```php
<?php
// api/src/ApiResource/Product.php
namespace App\ApiResource;

use ApiPlatform\Doctrine\Orm\Filter\ComparisonFilter;
use ApiPlatform\Doctrine\Orm\Filter\ExactFilter;
use ApiPlatform\Metadata\ApiResource;
use ApiPlatform\Metadata\GetCollection;
use ApiPlatform\Metadata\QueryParameter;

#[ApiResource]
#[GetCollection(
    parameters: [
        'price' => new QueryParameter(
            filter: new ComparisonFilter(new ExactFilter()),
            property: 'price',
        ),
    ],
)]
class Product
{
    // ...
}
```

Given that the collection endpoint is `/products`, you can filter products by price range with the
following queries:

- `/products?price[gt]=10` — products whose price is strictly greater than 10
- `/products?price[gte]=10` — products whose price is greater than or equal to 10
- `/products?price[lt]=100` — products whose price is strictly less than 100
- `/products?price[lte]=100` — products whose price is less than or equal to 100
- `/products?price[ne]=0` — products whose price is not equal to 0

### Range Queries

`ComparisonFilter` provides a native `between` operator
(`ApiPlatform\Doctrine\Orm\Filter\ComparisonFilter::OPERATOR_BETWEEN`, value `between`) for range
queries: `?property[between]=<min>..<max>`. Both bounds are required, must be numeric, and are
separated by two dots (`..`):

```http
GET /products?price[between]=10..100
```

This returns all products whose price is between 10 and 100 inclusive. On Doctrine ORM, it compiles
to a single SQL `BETWEEN` clause:

```sql
o.price BETWEEN :price_1 AND :price_2
```

When both bounds are equal (`?price[between]=10..10`), the filter collapses the range to an equality
(`o.price = :price`) instead of a `BETWEEN` clause. On Doctrine MongoDB ODM, which has no native
`BETWEEN` operator, the same `[between]=X..Y` syntax is translated to the native `gte`/`lte` pair on
the field instead.

`[between]` only accepts numeric bounds. To range-filter a `DateTime` property, combine `gte` and
`lte` (or `gt` and `lt`) explicitly instead — see [DateTime Support](#datetime-support) below:

```http
GET /events?startDate[gte]=2025-01-01&startDate[lte]=2025-12-31
```

### DateTime Support

`ComparisonFilter` accepts `DateTimeInterface` values. When the underlying property is typed as a
`DateTime` or `DateTimeImmutable`, API Platform automatically casts the raw string from the query
string into a `DateTimeImmutable` before passing it to the filter. Any format accepted by the PHP
[`DateTimeImmutable` constructor](https://www.php.net/manual/en/datetime.construct.php) is valid.

```php
<?php
// api/src/ApiResource/Event.php
namespace App\ApiResource;

use ApiPlatform\Doctrine\Orm\Filter\ComparisonFilter;
use ApiPlatform\Doctrine\Orm\Filter\ExactFilter;
use ApiPlatform\Metadata\ApiResource;
use ApiPlatform\Metadata\GetCollection;
use ApiPlatform\Metadata\QueryParameter;

#[ApiResource]
#[GetCollection(
    parameters: [
        'startDate' => new QueryParameter(
            filter: new ComparisonFilter(new ExactFilter()),
            property: 'startDate',
        ),
    ],
)]
class Event
{
    // ...
}
```

Example request to fetch events starting after a given date:

```http
GET /events?startDate[gt]=2025-01-01T00:00:00Z
```

### UUID Support

`ComparisonFilter` can also wrap `UuidFilter` to enable comparison operators on UUID columns. This
is especially useful for cursor-based pagination on time-ordered UUIDs (UUID v7), where the
lexicographic order of UUIDs matches their chronological order.

```php
<?php
// api/src/ApiResource/Device.php
namespace App\ApiResource;

use ApiPlatform\Doctrine\Orm\Filter\ComparisonFilter;
use ApiPlatform\Doctrine\Orm\Filter\UuidFilter;
use ApiPlatform\Metadata\ApiResource;
use ApiPlatform\Metadata\GetCollection;
use ApiPlatform\Metadata\QueryParameter;

#[ApiResource]
#[GetCollection(
    parameters: [
        'id' => new QueryParameter(
            filter: new ComparisonFilter(new UuidFilter()),
            property: 'id',
        ),
    ],
)]
class Device
{
    // ...
}
```

Example requests:

- `/devices?id[gt]=0192d4e0-7b5a-7a3f-9e1c-4b8f2a1c3d5e` — devices created after the given UUID
- `/devices?id[gte]=...&id[lte]=...` — devices within a UUID range
- `/devices?id[ne]=...` — exclude a specific device

`UuidFilter` handles the conversion of UUID strings to their database binary representation via
Doctrine's type system, which is required for correct comparisons on binary UUID columns.

### OpenAPI Documentation

`ComparisonFilter` automatically generates six OpenAPI query parameters for each configured
parameter key, one per operator. For a parameter named `price`, the generated parameters are
`price[gt]`, `price[gte]`, `price[lt]`, `price[lte]`, `price[ne]`, and `price[between]`.

## Date Filter

> [!NOTE] `DateFilter` is a kept filter: there is no modern replacement for it.
> [`ComparisonFilter`](#comparison-filter) performs plain `gt`/`gte`/`lt`/`lte`/`ne` comparisons and
> provides a numeric-only `between` operator, but does not replicate `DateFilter`'s per-property
> [`null` management](#managing-null-values), its automatic `\DateTime`/`\DateTimeImmutable` binding
> based on the Doctrine column type, its tolerant handling of invalid or empty date values, or its
> inclusive `before`/`after` versus exclusive `strictly_before`/`strictly_after` URL vocabulary.
> Keep `DateFilter` and declare it through a `QueryParameter`.

Since API Platform 5.0, the ORM and ODM `DateFilter` classes implement `FilterInterface` directly
instead of extending `AbstractFilter`. Their syntax and behavior are unchanged. Both classes were
already final, so this change only affects code that checks or type-hints them as `AbstractFilter`;
use `FilterInterface` or the interface for the capability your code requires instead.

The date filter allows filtering a collection by date intervals.

Syntax: `?property[<after|before|strictly_after|strictly_before>]=value`

The value can take any date format supported by the
[`\DateTime` constructor](https://www.php.net/manual/en/datetime.construct.php).

The `after` and `before` filters will filter including the value whereas `strictly_after` and
`strictly_before` will filter excluding the value.

Like other filters, the Date Filter must be explicitly enabled:

### Date Filter using the QueryParameter Syntax (recommended)

```php
<?php
// api/src/ApiResource/Offer.php
namespace App\ApiResource;

#[GetCollection(
    parameters: [
        'created' => new QueryParameter(
            filter: new DateFilter(),
            property: 'createdAt' // Facultative if you use the exact property name for the parameter name (for e.g., if you use "createdAt" instead of "created", the property is auto-discovered)
        ),
    ],
)]
class Offer
{
    // ...
}
```

> [!NOTE] Instantiating a legacy filter with `new` (e.g. `new DateFilter()`) directly inside a
> `QueryParameter` logs a cosmetic `ManagerRegistry must be initialized before accessing it.` ALERT
> at cache warmup — filtering still works correctly. To silence it, reference the filter by its
> service id (a string) instead of an inline object, or wrap it in a [`ChainFilter`](#chain-filter),
> which suppresses the warmup call. See
> [issue #7361](https://github.com/api-platform/core/issues/7361).
>
> For other syntaxes, for e.g., if you want to new syntax with the ApiResource attribute take a look
> [in the Introduction section](#introduction).

### Input format

Since API Platform 5.1, the `format` argument of the ORM and ODM `DateFilter` restricts the accepted
input to a single
[date format](https://www.php.net/manual/en/datetime.format.php#refsect1-datetime.format-parameters):

```php
<?php
// api/src/ApiResource/Article.php
namespace App\ApiResource;

use ApiPlatform\Doctrine\Orm\Filter\DateFilter;
use ApiPlatform\Metadata\GetCollection;
use ApiPlatform\Metadata\QueryParameter;

#[GetCollection(
    parameters: [
        'publishedAt' => new QueryParameter(filter: new DateFilter(format: 'd/m/Y')),
    ],
)]
class Article
{
    // ...
}
```

A request such as `/articles?publishedAt[before]=20/03/2022` is then parsed with
`DateTimeImmutable::createFromFormat`. Parsing is strict: the time part resets to midnight when the
format does not define it, and values that overflow (such as `32/03/2022`) or carry trailing data
are rejected. Like any other invalid date, a rejected value is ignored by the filter. The documented
JSON Schema and OpenAPI type of the parameter is a plain `string`, without `format: date`.

Without `format`, the filter accepts any value supported by the `\DateTime` constructor.

### Validation

Since API Platform 5.1, the value of a `DateFilter` parameter is validated. Its JSON Schema is an
object with one string per operator (`after`, `before`, `strictly_after` and `strictly_before`), and
the parameter is checked against it. A request that does not match, such as an unknown operator, an
empty value or an array as the value of an operator, is rejected with a `422` response. The
violation is reported on the operator property path:

```http
GET /articles?publishedAt[after][]=2024-01-01
```

The response has a violation on `publishedAt[after]` with the message
`This value should be of type string.`

The same applies to the Laravel [`DateFilter`](../laravel/filters.md#date). A value that is a string
but not a valid date is still ignored by the filter.

### Date Filter using the ApiFilter Attribute Syntax (not recommended)

Basically the ApiFilter declares the correct service under the hood. We recommend to use
`QueryParameter` as they're more declarative and hide less complexity.

<code-selector>

```php
<?php
// api/src/ApiResource/Offer.php
namespace App\ApiResource;

use ApiPlatform\Metadata\ApiFilter;
use ApiPlatform\Metadata\ApiResource;
use ApiPlatform\Doctrine\Orm\Filter\DateFilter;

#[ApiResource]
#[ApiFilter(DateFilter::class, properties: ['createdAt'])]
class Offer
{
    // ...
}
```

```yaml
# config/services.yaml
services:
    offer.date_filter:
        parent: "api_platform.doctrine.orm.date_filter"
        arguments: [{ createdAt: ~ }]
        tags: ["api_platform.filter"]
        # The following are mandatory only if a _defaults section is defined with inverted values.
        # You may want to isolate filters in a dedicated file to avoid adding the following lines (by adding them in the "defaults" section)
        autowire: false
        autoconfigure: false
        public: false

# config/api/Offer.yaml
App\ApiResource\Offer:
    # ...
    operations:
        ApiPlatform\Metadata\GetCollection:
            filters: ["offer.date_filter"]
```

</code-selector>

### Result using the Date Filter

Given that the collection endpoint is `/offers`, you can filter offers by date with the following
query: `/offers?createdAt[after]=2018-03-19`.

It will return all offers where `createdAt` is superior or equal to `2018-03-19`.

### Managing `null` Values

The date filter is able to deal with date properties having `null` values. Four behaviors are
available at the property level of the filter:

| Description                          | Strategy to set                                                                                                           |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------- |
| Use the default behavior of the DBMS | `null`                                                                                                                    |
| Exclude items                        | `ApiPlatform\Doctrine\Common\Filter\DateFilterInterface::EXCLUDE_NULL` (`exclude_null`)                                   |
| Consider items as oldest             | `ApiPlatform\Doctrine\Common\Filter\DateFilterInterface::INCLUDE_NULL_BEFORE` (`include_null_before`)                     |
| Consider items as youngest           | `ApiPlatform\Doctrine\Common\Filter\DateFilterInterface::INCLUDE_NULL_AFTER` (`include_null_after`)                       |
| Always include items                 | `ApiPlatform\Doctrine\Common\Filter\DateFilterInterface::INCLUDE_NULL_BEFORE_AND_AFTER` (`include_null_before_and_after`) |

For instance, exclude entries with a property value of `null` with the following service definition:

#### Managing `null` Values with the Date Filter using the QueryParameter Syntax (recommended)

```php
<?php
// api/src/ApiResource/Offer.php
namespace App\ApiResource;

use ApiPlatform\Doctrine\Common\Filter\DateFilterInterface;
use ApiPlatform\Metadata\QueryParamater;
use ApiPlatform\Metadata\Get;
use ApiPlatform\Doctrine\Orm\Filter\DateFilter;

#[Get(parameters: [
    'dateProperty' => new QueryParameter(
        filter: new DateFilter(),
        filterContext: DateFilterInterface::EXCLUDE_NULL,
    ),
])]
class Offer
{
    // ...
}
```

Or you can also use the `properties` attribute on the `DateFilter` to apply your
[`null` strategy](#managing-null-values):

```php
<?php
// api/src/ApiResource/Offer.php
namespace App\ApiResource;

use ApiPlatform\Doctrine\Common\Filter\DateFilterInterface;
use ApiPlatform\Metadata\QueryParamater;
use ApiPlatform\Metadata\Get;
use ApiPlatform\Doctrine\Orm\Filter\DateFilter;

#[Get(parameters: [
    'dateProperty' => new QueryParameter(
        filter: new DateFilter(properties: ['dateProperty' => DateFilterInterface::EXCLUDE_NULL]),
    ),
])]
class Offer
{
    // ...
}
```

> [!NOTE] The inline `new DateFilter(...)` instances above trigger the same cosmetic warmup ALERT
> described [above](#date-filter-using-the-queryparameter-syntax-recommended)
> ([#7361](https://github.com/api-platform/core/issues/7361)). Use a service id or a
> [`ChainFilter`](#chain-filter) to silence it.
>
> For other syntaxes, for e.g., if you want to new syntax with the ApiResource attribute take a look
> [in the Introduction section](#introduction).

## Chain Filter

> [!NOTE] Since API Platform 4.4, `ChainFilter` is available for both Doctrine ORM
> (`ApiPlatform\Doctrine\Orm\Filter\ChainFilter`) and MongoDB ODM
> (`ApiPlatform\Doctrine\Odm\Filter\ChainFilter`).

`ChainFilter` is a decorator that composes several filters on a single query parameter key. Each
wrapped filter self-selects by the shape of the incoming value: `ComparisonFilter` and `DateFilter`
ignore plain scalar values (they only react to their operator-map syntax, e.g. `[gt]`/`[lt]` or
`[before]`/`[after]`), while `ExactFilter` and `PartialSearchFilter` ignore operator-map arrays.
This lets you combine, for instance, an exact match and a full `DateFilter` on the same property
without changing the URL vocabulary of either.

The canonical use case is adding exact-match filtering to a date property while keeping
`DateFilter`'s null management and `before`/`after`/`strictly_before`/`strictly_after` semantics
intact:

```php
<?php
// api/src/ApiResource/Person.php
namespace App\ApiResource;

use ApiPlatform\Doctrine\Orm\Filter\ChainFilter;
use ApiPlatform\Doctrine\Orm\Filter\DateFilter;
use ApiPlatform\Doctrine\Orm\Filter\ExactFilter;
use ApiPlatform\Metadata\ApiResource;
use ApiPlatform\Metadata\GetCollection;
use ApiPlatform\Metadata\QueryParameter;

#[ApiResource]
#[GetCollection(
    parameters: [
        'birthdate' => new QueryParameter(
            property: 'birthdate',
            filter: new ChainFilter([
                new ExactFilter(),
                new DateFilter(),
            ]),
        ),
    ],
)]
class Person
{
    // ...
}
```

Given that the collection endpoint is `/people`, both of the following queries work on the same
`birthdate` parameter:

- `/people?birthdate=1999-12-31` — exact match, handled by `ExactFilter`
- `/people?birthdate[after]=1999-01-01` — date interval, handled by `DateFilter`
- `/people?birthdate[strictly_before]=2000-01-01` — date interval, handled by `DateFilter`

`ChainFilter` forwards `ManagerRegistry` and `Logger` to any wrapped filter that needs them, and
merges the OpenAPI parameters documented by every wrapped filter. Because it manages this injection
itself, wrapping a legacy filter in a `ChainFilter` also suppresses the cosmetic
`ManagerRegistry must be initialized before accessing it.` ALERT described in the
[#7361 note](#date-filter-using-the-queryparameter-syntax-recommended) — it is a valid alternative
to referencing the filter by service id when you need to compose it with another filter on the same
key.

## Subtype Filter

> [!NOTE] Since API Platform 5.1, `SubtypeFilter` is available for Doctrine ORM
> (`ApiPlatform\Doctrine\Orm\Filter\SubtypeFilter`). It is not available for MongoDB ODM.

When a resource is backed by a Doctrine inheritance hierarchy (single table or class table), a
property declared on a subclass cannot be referenced in DQL from the parent entity. `SubtypeFilter`
is a decorator that solves this: it applies the filter it wraps to the rows of a given subtype only.

The `QueryParameter`'s `property` is the property of the subtype. Internally the filter generates:

```sql
root INSTANCE OF Subtype AND root.id IN (SELECT sub.id FROM Subtype sub WHERE <decorated filter>)
```

Constructor: `new SubtypeFilter(string $subtype, FilterInterface $filter, bool $strict = true)`.
`$subtype` is an entity, a mapped superclass or an interface. It is expanded to the topmost mapped
entities of the queried hierarchy that are instances of it, so a mapped superclass or an interface
matches every entity that extends or implements it. New subclasses are picked up automatically. If
no mapped entity matches, a `RuntimeException` is thrown.

```php
<?php
// api/src/Entity/Vehicle.php
namespace App\Entity;

use ApiPlatform\Doctrine\Orm\Filter\ComparisonFilter;
use ApiPlatform\Doctrine\Orm\Filter\ExactFilter;
use ApiPlatform\Doctrine\Orm\Filter\SubtypeFilter;
use ApiPlatform\Metadata\ApiResource;
use ApiPlatform\Metadata\GetCollection;
use ApiPlatform\Metadata\QueryParameter;
use Doctrine\ORM\Mapping as ORM;

#[ApiResource(operations: [
    new GetCollection(parameters: [
        'seats' => new QueryParameter(
            filter: new SubtypeFilter(Car::class, new ExactFilter()),
            property: 'seats',
        ),
        'seatsOrOtherType' => new QueryParameter(
            filter: new SubtypeFilter(Car::class, new ExactFilter(), strict: false),
            property: 'seats',
        ),
        'horsepower' => new QueryParameter(
            filter: new SubtypeFilter(MotorVehicle::class, new ComparisonFilter(new ExactFilter())),
            property: 'horsepower',
        ),
    ]),
])]
#[ORM\Entity]
#[ORM\InheritanceType('SINGLE_TABLE')]
#[ORM\DiscriminatorColumn(name: 'type')]
#[ORM\DiscriminatorMap([
    'car' => Car::class,
    'sports_car' => SportsCar::class,
    'truck' => Truck::class,
    'bicycle' => Bicycle::class,
])]
abstract class Vehicle
{
    // id, name
}
```

Here `Car` declares `seats`, and `MotorVehicle` is a mapped superclass declaring `horsepower` that
`Car`, `SportsCar` and `Truck` extend.

The query parameter has the shape of the decorated filter:

- `/vehicles?seats=4` — cars with 4 seats, including subclasses of `Car` such as `SportsCar`. The
  array form `?seats[]=4&seats[]=2` is also supported, as `ExactFilter` does.
- `/vehicles?horsepower[gte]=300&horsepower[lt]=400` — every motor vehicle with at least 300 and
  fewer than 400 horsepower.

### Strict and Non-Strict Mode

With `strict: true` (the default), only rows of the subtype that match the condition are returned.

With `strict: false`, the result contains the rows of the subtype that match, plus every row of
other types, as the condition does not apply to them. `/vehicles?seatsOrOtherType=4` returns the
cars with 4 seats and all the vehicles that are not cars.

### Using SubtypeFilter in an OrFilter

Inside an `OrFilter`, `SubtypeFilter` always behaves as strict. A non-strict condition would match
every row of other types and make the whole disjunction match everything.

### OpenAPI and JSON Schema

The OpenAPI parameter and the JSON Schema come from the decorated filter.

### Limitations

- Composite identifiers are not supported.
- Only properties declared on the subtype itself are supported. Nested paths such as `owner.name`
  are not.
- Doctrine ORM only. There is no MongoDB ODM implementation.

## Boolean Filter

> [!TIP] Consider using [`ExactFilter`](#exact-filter) as a modern replacement. `ExactFilter` does
> not extend `AbstractFilter` and works natively with `QueryParameter`. For a boolean field, declare
> the parameter type and disable the array variant so a single `?field=true` parameter is exposed
> (without `castToArray: false`, `ExactFilter` also documents a `field[]` array variant):
>
> ```php
> 'isAvailableGenericallyInMyCountry' => new QueryParameter(
>     filter: new ExactFilter(),
>     schema: ['type' => 'boolean'],
>     castToNativeType: true,
>     castToArray: false,
> ),
> ```

The boolean filter allows you to search on boolean fields and values.

Syntax: `?property=<true|false|1|0>`

Enable the filter:

### Boolean Filter using the QueryParameter Syntax

```php
<?php
// api/src/ApiResource/Offer.php
namespace App\ApiResource;

use ApiPlatform\Metadata\QueryParameter;
use ApiPlatform\Metadata\GetCollection;
use ApiPlatform\Metadata\ApiResource;
use ApiPlatform\Doctrine\Orm\Filter\BooleanFilter;

#[GetCollection(
    parameters: [
        'isAvailableGenericallyInMyCountry' => new QueryParameter(filter: new BooleanFilter()),
    ]
)]
class Offer
{
    // ...
}
```

> [!TIP] For other syntaxes, for e.g., if you want to new syntax with the ApiResource attribute take
> a look [in the Introduction section](#introduction).

### Result using the Boolean Filter

Given that the collection endpoint is `/offers`, you can filter offers with the following query:
`/offers?isAvailableGenericallyInMyCountry=true`.

It will return all offers where `isAvailableGenericallyInMyCountry` equals `true`.

## Numeric Filter

> [!TIP] For comparison operations on numeric fields, consider using
> [`ComparisonFilter`](#comparison-filter) wrapping `ExactFilter`. `ComparisonFilter` does not
> extend `AbstractFilter`, works natively with `QueryParameter`, and provides `gt`, `gte`, `lt`,
> `lte`, and `ne` operators. For exact numeric matching, `ExactFilter` alone is sufficient.

The numeric filter allows you to search on numeric fields and values.

Syntax: `?property=<int|bigint|decimal...>`

Enable the filter:

### Numeric Filter using the QueryParameter Syntax

```php
<?php
// api/src/ApiResource/Offer.php
namespace App\ApiResource;

use ApiPlatform\Metadata\QueryParameter;
use ApiPlatform\Metadata\GetCollection;
use ApiPlatform\Metadata\ApiResource;
use ApiPlatform\Doctrine\Orm\Filter\NumericFilter;

#[GetCollection(
    parameters: [
        'sold' => new QueryParameter(filter: new NumericFilter()),
    ]
)]
class Offer
{
    // ...
}
```

> [!TIP] For other syntaxes, for e.g., if you want to new syntax with the ApiResource attribute take
> a look [in the Introduction section](#introduction).

### Result using the Numeric Filter

Given that the collection endpoint is `/offers`, you can filter offers with the following query:
`/offers?sold=1`.

It will return all offers with `sold` equals `1`.

## Range Filter

> [!WARNING] `RangeFilter` is **deprecated** since API Platform 4.4 and will be **removed in API
> Platform 6.0**. Use [`ComparisonFilter`](#comparison-filter) wrapping `ExactFilter` instead: it
> does not extend `AbstractFilter`, works natively with `QueryParameter`, and covers the same syntax
> (`gt`/`gte`/`lt`/`lte` and a native `[between]=X..Y`, see [Range Queries](#range-queries)). See
> the [migration example](#example-migrating-a-rangefilter) below — the URL syntax is unchanged.

The range filter allows you to filter by a value lower than, greater than, lower than or equal,
greater than or equal and between two values.

Syntax: `?property[<lt|gt|lte|gte|between>]=value`

Enable the filter:

### Range Filter using the QueryParameter Syntax

```php
<?php
// api/src/ApiResource/Offer.php
namespace App\ApiResource;

use ApiPlatform\Metadata\QueryParameter;
use ApiPlatform\Metadata\GetCollection;
use ApiPlatform\Metadata\ApiResource;
use ApiPlatform\Doctrine\Orm\Filter\RangeFilter;

#[GetCollection(
    parameters: [
        'price' => new QueryParameter(filter: new RangeFilter()),
    ]
)]
class Offer
{
    // ...
}
```

> [!NOTE] `new RangeFilter()` inline triggers the same cosmetic warmup ALERT described in the
> [#7361 note](#date-filter-using-the-queryparameter-syntax-recommended). Use a service id or a
> [`ChainFilter`](#chain-filter) to silence it.
>
> For other syntaxes, for e.g., if you want to new syntax with the ApiResource attribute take a look
> [in the Introduction section](#introduction).

### Result using the Range Filter

Given that the collection endpoint is `/offers`, you can filter the price with the following query:
`/offers?price[between]=12.99..15.99`.

It will return all offers with `price` between 12.99 and 15.99.

You can filter offers by joining two values, for example: `/offers?price[gt]=12.99&price[lt]=19.99`.

## Exists Filter

Since API Platform 5.0, the ORM and ODM `ExistsFilter` classes implement `FilterInterface` directly
instead of extending `AbstractFilter`. Their syntax and behavior are unchanged. Both classes were
already final, so this change only affects code that checks or type-hints them as `AbstractFilter`;
use `FilterInterface` or the interface for the capability your code requires instead.

The "exists" filter allows you to select items based on a nullable field value. It will also check
the emptiness of a collection association.

Syntax: `?exists[property]=<true|false|1|0>`

Enable the filter:

### Exists Filter using the QueryParameter Syntax

```php
<?php
// api/src/ApiResource/Offer.php
namespace App\ApiResource;

use ApiPlatform\Metadata\QueryParameter;
use ApiPlatform\Metadata\GetCollection;
use ApiPlatform\Metadata\ApiResource;
use ApiPlatform\Doctrine\Orm\Filter\ExistsFilter;

#[GetCollection(
    parameters: [
        'transportFees' => new QueryParameter(filter: new ExistsFilter()),
    ]
)]
class Offer
{
    // ...
}
```

> [!NOTE] `new ExistsFilter()` inline triggers the same cosmetic warmup ALERT described in the
> [#7361 note](#date-filter-using-the-queryparameter-syntax-recommended). Use a service id or a
> [`ChainFilter`](#chain-filter) to silence it.
>
> For other syntaxes, for e.g., if you want to new syntax with the ApiResource attribute take a look
> [in the Introduction section](#introduction).

### Result using the Exists Filter

Given that the collection endpoint is `/offers`, you can filter offers on the nullable field with
the following query: `/offers?exists[transportFees]=true`.

It will return all offers where `transportFees` is not `null`.

### Using a Custom Exists Query Parameter Name (deprecated)

> [!TIP] Since API Platform 4.2 defined the query parameter yourself and you don't need the above
> configuration.

A conflict will occur if `exists` is also the name of a property with the search filter enabled.
Luckily, the query parameter name to use is configurable:

```yaml
# api/config/packages/api_platform.yaml
api_platform:
    collection:
        exists_parameter_name: "not_null" # the URL query parameter to use is now "not_null"
```

## Order Filter (Sorting)

> [!TIP] Consider using [`SortFilter`](#sort-filter) as a modern replacement. `SortFilter` does not
> extend `AbstractFilter` and works natively with `QueryParameter`.

The order filter allows sorting a collection against the given properties.

Syntax: `?order[property]=<asc|desc>`

Enable the filter:

### Order Filter using the QueryParameter Syntax

```php
<?php
// api/src/ApiResource/Offer.php
namespace App\ApiResource;

use ApiPlatform\Metadata\QueryParameter;
use ApiPlatform\Metadata\GetCollection;
use ApiPlatform\Metadata\ApiResource;
use ApiPlatform\Doctrine\Orm\Filter\OrderFilter;

#[GetCollection(
    parameters: [
        'transportFees' => new QueryParameter(filter: new OrderFilter()),
    ]
)]
class Offer
{
    // ...
}
```

Or you can define one Query Parameter `'order[:property]'`, which uses an Order Filter and allow you
to sort on all available properties, thanks to this code:

```php
<?php
// api/src/ApiResource/Offer.php
namespace App\ApiResource;

use ApiPlatform\Doctrine\Common\Filter\OrderFilterInterface;
use ApiPlatform\Metadata\QueryParameter;
use ApiPlatform\Metadata\GetCollection;
use ApiPlatform\Metadata\ApiResource;
use ApiPlatform\Doctrine\Orm\Filter\OrderFilter;

#[GetCollection(
    parameters: [
        'order[:property]' => new QueryParameter(filter: new OrderFilter()),
    ]
)]
class Offer
{
    // ...
}
```

After that, you can use it with the following query: `/offers?order[name]=desc&order[id]=asc`.

> [!TIP] For other syntaxes, for e.g., if you want to new syntax with the ApiResource attribute take
> a look [in the Introduction section](#introduction).

### Result using the Order Filter

Given that the collection endpoint is `/offers`, you can filter offers by name in ascending order
and then by ID in descending order with the following query:
`/offers?order[name]=desc&order[id]=asc`.

### Basic Directions Strategies with the Order Filter

By default, whenever the query does not specify the direction explicitly (e.g.:
`/offers?order[name]&order[id]`), filters will not be applied unless you configure a default order
direction to use:

#### Basic Strategies

| Description | Strategy to set                                                                    |
| ----------- | ---------------------------------------------------------------------------------- |
| Ascending   | `ApiPlatform\Doctrine\Common\Filter\OrderFilterInterface::DIRECTION_DESC` (`DESC`) |
| Descending  | `ApiPlatform\Doctrine\Common\Filter\OrderFilterInterface::DIRECTION_ASC` (`ASC`)   |

#### Other Strategies

For other sort strategies (about `null` values), please refer to the
[Handling Null Values with the Order Filter section](#comparing-with-null-values-using-order-filter).

#### Order Filter Direction using the QueryParameter Syntax

```php
<?php
// api/src/ApiResource/Offer.php
namespace App\ApiResource;

use ApiPlatform\Doctrine\Common\Filter\OrderFilterInterface;
use ApiPlatform\Metadata\QueryParameter;
use ApiPlatform\Metadata\GetCollection;
use ApiPlatform\Metadata\ApiResource;
use ApiPlatform\Doctrine\Orm\Filter\OrderFilter;

#[GetCollection(
    parameters: [
        'id' => new QueryParameter(filter: new OrderFilter(), filterContext: OrderFilterInterface::DIRECTION_ASC ),
        'name' => new QueryParameter(filter: new OrderFilter(), filterContext: OrderFilterInterface::DIRECTION_DESC),
    ]
)]
class Offer
{
    // ...
}
```

Or you can also use the `properties` attribute on the `OrderFilter` to apply your
[`direction` strategy](#basic-directions-strategies-with-the-order-filter):

```php
<?php
// api/src/ApiResource/Offer.php
namespace App\ApiResource;

use ApiPlatform\Doctrine\Common\Filter\OrderFilterInterface;
use ApiPlatform\Metadata\QueryParameter;
use ApiPlatform\Metadata\GetCollection;
use ApiPlatform\Metadata\ApiResource;
use ApiPlatform\Doctrine\Orm\Filter\OrderFilter;

#[GetCollection(
    parameters: [
        'id' => new QueryParameter(filter: new OrderFilter(properties: ['id' => OrderFilterInterface::DIRECTION_ASC])),
        'name' => new QueryParameter(filter: new OrderFilter(properties: ['name' => OrderFilterInterface::DIRECTION_DESC])),
    ]
)]
class Offer
{
    // ...
}
```

### Comparing with Null Values using Order Filter

When the property used for ordering can contain `null` values, you may want to specify how `null`
values are treated in the comparison:

| Description                          | Strategy to set                                                                                      |
| ------------------------------------ | ---------------------------------------------------------------------------------------------------- |
| Use the default behavior of the DBMS | `null`                                                                                               |
| Consider items as smallest           | `ApiPlatform\Doctrine\Common\Filter\OrderFilterInterface::NULLS_SMALLEST` (`nulls_smallest`)         |
| Consider items as largest            | `ApiPlatform\Doctrine\Common\Filter\OrderFilterInterface::NULLS_LARGEST` (`nulls_largest`)           |
| Order items always first             | `ApiPlatform\Doctrine\Common\Filter\OrderFilterInterface::NULLS_ALWAYS_FIRST` (`nulls_always_first`) |
| Order items always last              | `ApiPlatform\Doctrine\Common\Filter\OrderFilterInterface::NULLS_ALWAYS_LAST` (`nulls_always_last`)   |

> [!TIP] For other sort strategies (including `ASC` and `DESC`), please refer to the
> [Handling Basic Directions with the Order Filter section](#basic-directions-strategies-with-the-order-filter).

For instance, treat entries with a property value of `null` as the smallest, with the following
service definition:

### Comparing with Null Values using Order Filter using the Query Parameter Syntax

```php
<?php
// api/src/ApiResource/Offer.php
namespace App\ApiResource;

use ApiPlatform\Doctrine\Common\Filter\OrderFilterInterface;
use ApiPlatform\Metadata\QueryParameter;
use ApiPlatform\Metadata\GetCollection;
use ApiPlatform\Metadata\ApiResource;
use ApiPlatform\Doctrine\Orm\Filter\OrderFilter;

#[GetCollection(
    parameters: [
        'nulls_comparison' => new QueryParameter(
            filter: new OrderFilter(),
            property: 'validFrom',
            filterContext: OrderFilterInterface::NULLS_SMALLEST,
        ),
        'default_direction' => new QueryParameter(
            filter: new OrderFilter(),
            property: 'validFrom',
            filterContext: OrderFilterInterface::DIRECTION_DESC,
        ),
    ]
)]
class Offer
{
    // ...
}
```

## Sort Filter

The `SortFilter` is a parameter-based filter designed exclusively for use with `QueryParameter`.
Unlike the [`OrderFilter`](#order-filter-sorting), it does not extend `AbstractFilter` and works
with a single parameter per sorted property. This makes it straightforward to declare sort
parameters with full control over naming and behavior.

**ORM**: `ApiPlatform\Doctrine\Orm\Filter\SortFilter` **ODM**:
`ApiPlatform\Doctrine\Odm\Filter\SortFilter`

### Basic Usage

Each `QueryParameter` using `SortFilter` controls sorting for one property. The filter accepts
`asc`, `desc`, `ASC`, and `DESC` as values. Any other value causes a 422 validation error, because
the filter publishes a JSON Schema `enum` constraint automatically.

```php
<?php
// api/src/Entity/Book.php
namespace App\Entity;

use ApiPlatform\Doctrine\Orm\Filter\SortFilter;
use ApiPlatform\Metadata\ApiResource;
use ApiPlatform\Metadata\GetCollection;
use ApiPlatform\Metadata\QueryParameter;

#[ApiResource(
    operations: [
        new GetCollection(
            parameters: [
                'order' => new QueryParameter(filter: new SortFilter(), property: 'name'),
                'orderDate' => new QueryParameter(filter: new SortFilter(), property: 'createdAt'),
            ]
        ),
    ]
)]
class Book
{
    // ...
}
```

Clients can then sort with:

- `GET /books?order=asc` — sort by name ascending
- `GET /books?orderDate=desc` — sort by creation date descending
- `GET /books?order=asc&orderDate=desc` — combine both

### Handling Null Values

When a sorted property can be `null`, use the `nullsComparison` constructor argument to specify how
null values are ordered relative to non-null values:

| Strategy                        | Constant                                   |
| ------------------------------- | ------------------------------------------ |
| Use the default DBMS behavior   | `null` (default)                           |
| Null values always sort first   | `OrderFilterInterface::NULLS_ALWAYS_FIRST` |
| Null values always sort last    | `OrderFilterInterface::NULLS_ALWAYS_LAST`  |
| Null values treated as smallest | `OrderFilterInterface::NULLS_SMALLEST`     |
| Null values treated as largest  | `OrderFilterInterface::NULLS_LARGEST`      |

```php
<?php
// api/src/Entity/Book.php
namespace App\Entity;

use ApiPlatform\Doctrine\Common\Filter\OrderFilterInterface;
use ApiPlatform\Doctrine\Orm\Filter\SortFilter;
use ApiPlatform\Metadata\ApiResource;
use ApiPlatform\Metadata\GetCollection;
use ApiPlatform\Metadata\QueryParameter;

#[ApiResource(
    operations: [
        new GetCollection(
            parameters: [
                'order' => new QueryParameter(filter: new SortFilter(), property: 'name'),
                'orderDate' => new QueryParameter(
                    filter: new SortFilter(nullsComparison: OrderFilterInterface::NULLS_ALWAYS_LAST),
                    property: 'createdAt'
                ),
            ]
        ),
    ]
)]
class Book
{
    // ...
}
```

### Sorting by Nested Properties

The `SortFilter` supports dot notation to sort by properties of related entities (associations). API
Platform resolves the necessary JOINs (ORM) or aggregation pipeline stages (ODM) at metadata time,
so no runtime overhead is added for each request.

```php
<?php
// api/src/Entity/Employee.php
namespace App\Entity;

use ApiPlatform\Doctrine\Common\Filter\OrderFilterInterface;
use ApiPlatform\Doctrine\Orm\Filter\SortFilter;
use ApiPlatform\Metadata\ApiResource;
use ApiPlatform\Metadata\GetCollection;
use ApiPlatform\Metadata\QueryParameter;
use Doctrine\ORM\Mapping as ORM;

#[ApiResource(
    operations: [
        new GetCollection(
            parameters: [
                // Sort by a direct property of the related entity (one hop)
                'orderDept' => new QueryParameter(
                    filter: new SortFilter(),
                    property: 'department.name'
                ),
                // Sort by a property two hops away (employee → department → company)
                'orderCompany' => new QueryParameter(
                    filter: new SortFilter(nullsComparison: OrderFilterInterface::NULLS_ALWAYS_LAST),
                    property: 'department.company.name'
                ),
            ]
        ),
    ]
)]
class Employee
{
    #[ORM\ManyToOne(targetEntity: Department::class)]
    private Department $department;

    // ...
}
```

Example queries:

- `GET /employees?orderDept=asc` — sort by department name
- `GET /employees?orderCompany=desc` — sort by company name through two associations

### MongoDB ODM Usage

For MongoDB ODM, the `SortFilter` uses the aggregation pipeline. References between documents must
use `storeAs: 'id'` (not DBRef) for the `$lookup` stage to work correctly. Embedded documents are
accessed via dot notation without a `$lookup`.

```php
<?php
// api/src/Document/Employee.php
namespace App\Document;

use ApiPlatform\Doctrine\Common\Filter\OrderFilterInterface;
use ApiPlatform\Doctrine\Odm\Filter\SortFilter;
use ApiPlatform\Metadata\ApiResource;
use ApiPlatform\Metadata\GetCollection;
use ApiPlatform\Metadata\QueryParameter;
use Doctrine\ODM\MongoDB\Mapping\Annotations as ODM;

#[ODM\Document]
#[ApiResource(
    operations: [
        new GetCollection(
            parameters: [
                'orderDept' => new QueryParameter(
                    filter: new SortFilter(),
                    property: 'department.name'
                ),
                'orderDate' => new QueryParameter(
                    filter: new SortFilter(nullsComparison: OrderFilterInterface::NULLS_ALWAYS_LAST),
                    property: 'createdAt'
                ),
            ]
        ),
    ]
)]
class Employee
{
    // storeAs: 'id' is required for $lookup to work; DBRef is not supported
    #[ODM\ReferenceOne(targetDocument: Department::class, storeAs: 'id')]
    private Department $department;

    // ...
}
```

## Migrating from ApiFilter to QueryParameter

API Platform 4.2+ introduces a new generation of filters designed to work natively with
`QueryParameter`. These filters do not extend `AbstractFilter` and avoid the issues that arise when
legacy filters are instantiated with `new` inside an attribute (missing `ManagerRegistry`,
`NameConverter`, `Logger`).

The following table shows how to replace each legacy filter. All modern replacements are available
for both Doctrine ORM (`ApiPlatform\Doctrine\Orm\Filter\*`) and MongoDB ODM
(`ApiPlatform\Doctrine\Odm\Filter\*`).

| Legacy filter (`AbstractFilter`)          | Modern replacement                                                                                            |
| ----------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `SearchFilter` (exact strategy)           | [`ExactFilter`](#exact-filter)                                                                                |
| `SearchFilter` (partial strategy)         | [`PartialSearchFilter`](#partial-search-filter)                                                               |
| `SearchFilter` (start strategy)           | [`StartSearchFilter`](#start-search-filter)                                                                   |
| `SearchFilter` (end strategy)             | [`EndSearchFilter`](#end-search-filter)                                                                       |
| `SearchFilter` (word_start strategy)      | [`WordStartSearchFilter`](#word-start-search-filter)                                                          |
| `SearchFilter` (relations / IRI matching) | [`IriFilter`](#iri-filter)                                                                                    |
| `BooleanFilter`                           | [`ExactFilter`](#exact-filter)                                                                                |
| `NumericFilter`                           | [`ExactFilter`](#exact-filter) (exact) or [`ComparisonFilter(new ExactFilter())`](#comparison-filter) (range) |
| `OrderFilter`                             | [`SortFilter`](#sort-filter)                                                                                  |
| `DateFilter`                              | Kept — declare it through a `QueryParameter`, same class, same `[before]`/`[after]` URL syntax (drop-in)      |
| `RangeFilter`                             | Kept — declare it through a `QueryParameter`, same class, same `[between]` URL syntax (drop-in)               |
| `ExistsFilter`                            | Kept — declare it through a `QueryParameter`, same class (drop-in)                                            |

There are two kinds of migration:

- **Replaced filters** (`SearchFilter`, `BooleanFilter`, `NumericFilter`, `BackedEnumFilter`,
  `OrderFilter`) — these are removed in 6.0. Swap the class for the modern equivalent shown above.
- **Kept filters** (`DateFilter`, `RangeFilter`, `ExistsFilter`) — these survive. Only the way you
  _declare_ them is deprecated (via `#[ApiFilter]` / extending `AbstractFilter`). Move the
  declaration to a `QueryParameter`; the class name and the URL syntax stay the same.

> [!NOTE] Declaring a kept filter as an inline `new` instance inside a `QueryParameter` (as shown in
> the examples below) logs a cosmetic `ManagerRegistry must be initialized before accessing it.`
> ALERT at cache warmup — filtering still works. Reference the filter by its service id (a string)
> instead, or wrap it in a [`ChainFilter`](#chain-filter) to silence it. See
> [issue #7361](https://github.com/api-platform/core/issues/7361).
>
> Also, when instantiating a filter inside a `QueryParameter`, always use named arguments
> (`new DateFilter(nullManagement: ...)` rather than positional). Filter constructors are refined
> across versions; named arguments keep your declarations forward-compatible.

### Example: Migrating a DateFilter

Before (legacy):

```php
<?php
use ApiPlatform\Doctrine\Orm\Filter\DateFilter;
use ApiPlatform\Metadata\ApiFilter;
use ApiPlatform\Metadata\ApiResource;

#[ApiResource]
#[ApiFilter(DateFilter::class, properties: ['createdAt'])]
class Offer
{
    // ...
}
```

After (modern):

```php
<?php
use ApiPlatform\Doctrine\Orm\Filter\DateFilter;
use ApiPlatform\Metadata\ApiResource;
use ApiPlatform\Metadata\GetCollection;
use ApiPlatform\Metadata\QueryParameter;

#[ApiResource]
#[GetCollection(
    parameters: [
        'createdAt' => new QueryParameter(
            filter: new DateFilter(),
            property: 'createdAt',
        ),
    ],
)]
class Offer
{
    // ...
}
```

`DateFilter` is kept: only the declaration style changes. The URL syntax is unchanged
(`?createdAt[before]=2025-01-01`, `?createdAt[after]=2025-01-01`, and the `strictly_*` variants),
and per-property null management still applies.

> [!NOTE] The `new DateFilter()` instance in the "modern" example above triggers the same cosmetic
> warmup ALERT described in the
> [#7361 note](#date-filter-using-the-queryparameter-syntax-recommended). Use a service id or a
> [`ChainFilter`](#chain-filter) to silence it.

### Example: Migrating a RangeFilter

Before (legacy):

```php
<?php
use ApiPlatform\Doctrine\Orm\Filter\RangeFilter;
use ApiPlatform\Metadata\ApiFilter;
use ApiPlatform\Metadata\ApiResource;

#[ApiResource]
#[ApiFilter(RangeFilter::class, properties: ['price'])]
class Product
{
    // ...
}
```

After (modern):

```php
<?php
use ApiPlatform\Doctrine\Orm\Filter\RangeFilter;
use ApiPlatform\Metadata\ApiResource;
use ApiPlatform\Metadata\GetCollection;
use ApiPlatform\Metadata\QueryParameter;

#[ApiResource]
#[GetCollection(
    parameters: [
        'price' => new QueryParameter(
            filter: new RangeFilter(),
            property: 'price',
        ),
    ],
)]
class Product
{
    // ...
}
```

`RangeFilter` is kept: only the declaration style changes. The URL syntax is unchanged
(`?price[between]=10..100`, `?price[gt]=10&price[lt]=100`, …).

> [!TIP] Since API Platform 5.0, `ComparisonFilter` covers the full range syntax (including a native
> `[between]=X..Y`), and `RangeFilter` is deprecated in favor of it. When you upgrade to 5.0, switch
> `new RangeFilter()` to `new ComparisonFilter(new ExactFilter())` — the URL syntax is preserved.
>
> Also, the `new RangeFilter()` instance in the "modern" example above triggers the same cosmetic
> warmup ALERT described in the
> [#7361 note](#date-filter-using-the-queryparameter-syntax-recommended). Use a service id or a
> [`ChainFilter`](#chain-filter) to silence it.

### MongoDB ODM

The migration works the same way for MongoDB ODM — just use the ODM namespace:

```php
<?php
use ApiPlatform\Doctrine\Odm\Filter\ComparisonFilter;
use ApiPlatform\Doctrine\Odm\Filter\ExactFilter;
use ApiPlatform\Metadata\ApiResource;
use ApiPlatform\Metadata\GetCollection;
use ApiPlatform\Metadata\QueryParameter;

#[ApiResource]
#[GetCollection(
    parameters: [
        'price' => new QueryParameter(
            filter: new ComparisonFilter(new ExactFilter()),
            property: 'price',
        ),
    ],
)]
class Product
{
    // ...
}
```

The same modern filters are available for both ORM and ODM: `ExactFilter`, `PartialSearchFilter`,
`ComparisonFilter`, `SortFilter`, and `IriFilter`.

> [!NOTE] Legacy filters extending `AbstractFilter` still work with `QueryParameter` but may have
> issues with `nameConverter` when properties use camelCase names. If you encounter silent filter
> failures with camelCase properties (e.g., `createdAt`, `firstName`), upgrading to the modern
> filter equivalents listed above is the recommended solution.

## Filtering on Nested Properties

Parameter-based filters (`QueryParameter`) support nested/related properties via dot notation. The
following filters handle the necessary JOINs (ORM) or `$lookup`/`$unwind` pipeline stages (ODM)
automatically:

| Filter                | ORM nested support | ODM nested support |
| --------------------- | ------------------ | ------------------ |
| `SortFilter`          | Yes                | Yes                |
| `IriFilter`           | Yes                | Yes                |
| `ExactFilter`         | Yes                | Yes                |
| `PartialSearchFilter` | Yes                | Yes                |
| `FreeTextQueryFilter` | Yes (via delegate) | Yes (via delegate) |

Use the `property` argument on `QueryParameter` with dot notation to target nested properties:

```php
<?php
// api/src/Entity/Employee.php
namespace App\Entity;

use ApiPlatform\Doctrine\Orm\Filter\IriFilter;
use ApiPlatform\Doctrine\Orm\Filter\SortFilter;
use ApiPlatform\Metadata\ApiResource;
use ApiPlatform\Metadata\GetCollection;
use ApiPlatform\Metadata\QueryParameter;
use Doctrine\ORM\Mapping as ORM;

#[ApiResource(
    operations: [
        new GetCollection(
            parameters: [
                // Filter by the department IRI (direct association)
                'department' => new QueryParameter(filter: new IriFilter(), property: 'department'),
                // Sort by a property of the related department (one hop)
                'orderDept' => new QueryParameter(filter: new SortFilter(), property: 'department.name'),
                // Filter by company IRI through department (two hops)
                'departmentCompany' => new QueryParameter(
                    filter: new IriFilter(),
                    property: 'department.company'
                ),
                // Sort by company name (two hops)
                'orderCompany' => new QueryParameter(filter: new SortFilter(), property: 'department.company.name'),
            ]
        ),
    ]
)]
class Employee
{
    #[ORM\ManyToOne(targetEntity: Department::class)]
    private Department $department;

    // ...
}
```

Example queries:

- `GET /employees?department=/api/departments/1` — filter by department IRI
- `GET /employees?orderDept=asc` — sort by department name
- `GET /employees?departmentCompany=/api/companies/1` — filter by company through department
- `GET /employees?orderCompany=desc` — sort by company name

Multiple parameters targeting the same relation path share the same JOIN (ORM) or `$lookup` stage
(ODM), so there is no duplication in the generated query.

### Nested Properties with the Legacy ApiFilter Syntax (deprecated)

> [!WARNING] The legacy method using the `ApiFilter` attribute is **deprecated** and scheduled for
> **removal** in API Platform **6.0**. We strongly recommend migrating to the new `QueryParameter`
> syntax described above.

For legacy code, the built-in filters that extend `AbstractFilter` support nested properties using
the dot (`.`) syntax, e.g.:

<code-selector>

```php
<?php
// api/src/Entity/Offer.php
namespace App\Entity;

use ApiPlatform\Metadata\ApiFilter;
use ApiPlatform\Metadata\ApiResource;
use ApiPlatform\Doctrine\Orm\Filter\OrderFilter;
use ApiPlatform\Doctrine\Orm\Filter\SearchFilter;

#[ApiResource]
#[ApiFilter(OrderFilter::class, properties: ['product.releaseDate'])]
#[ApiFilter(SearchFilter::class, properties: ['product.color' => 'exact'])]
class Offer
{
    // ...
}
```

```yaml
# config/services.yaml
services:
    offer.order_filter:
        parent: "api_platform.doctrine.orm.order_filter"
        arguments: [{ product.releaseDate: ~ }]
        tags: ["api_platform.filter"]
        # The following are mandatory only if a _defaults section is defined with inverted values.
        # You may want to isolate filters in a dedicated file to avoid adding the following lines (by adding them in the "defaults" section)
        autowire: false
        autoconfigure: false
        public: false
    offer.search_filter:
        parent: "api_platform.doctrine.orm.search_filter"
        arguments: [{ product.color: "exact" }]
        tags: ["api_platform.filter"]
        # The following are mandatory only if a _defaults section is defined with inverted values.
        # You may want to isolate filters in a dedicated file to avoid adding the following lines (by adding them in the "defaults" section)
        autowire: false
        autoconfigure: false
        public: false

# config/api/Offer.yaml
App\Entity\Offer:
    # ...
    operations:
        ApiPlatform\Metadata\GetCollection:
            filters: ["offer.order_filter", "offer.search_filter"]
```

</code-selector>

The above allows you to find offers by their respective product's color:
`http://localhost:8000/api/offers?product.color=red`, or order offers by the product's release date:
`http://localhost:8000/api/offers?order[product.releaseDate]=desc`

## Enabling a Filter for All Properties of a Resource

> [!WARNING] The legacy method using the `ApiFilter` attribute is **deprecated** and scheduled for
> **removal** in API Platform **6.0**. We strongly recommend migrating to the new `QueryParameter`
> syntax, which is detailed in the [Introduction](#introduction). You can use the `:property`
> placeholder instead and it is recommended to use a filter for each type of data you are filtering.

As we have seen in previous examples, properties where filters can be applied must be explicitly
declared. If you don't care about security and performance (for e.g., an API with restricted
access), it is also possible to enable built-in filters for all properties:

<code-selector>

```php
<?php
// api/src/Entity/Offer.php
namespace App\Entity;

use ApiPlatform\Metadata\ApiFilter;
use ApiPlatform\Metadata\ApiResource;
use ApiPlatform\Doctrine\Orm\Filter\OrderFilter;

#[ApiResource]
#[ApiFilter(OrderFilter::class)]
class Offer
{
    // ...
}
```

```yaml
# config/services.yaml
services:
    offer.order_filter:
        parent: "api_platform.doctrine.orm.order_filter"
        arguments: [~] # Pass null to enable the filter for all properties
        tags: ["api_platform.filter"]
        # The following are mandatory only if a _defaults section is defined with inverted values.
        # You may want to isolate filters in a dedicated file to avoid adding the following lines (by adding them in the "defaults" section)
        autowire: false
        autoconfigure: false
        public: false

# config/api/Offer.yaml
App\Entity\Offer:
    # ...
    operations:
        ApiPlatform\Metadata\GetCollection:
            filters: ["offer.order_filter"]
```

</code-selector>

**Note: Filters on nested properties must still be enabled explicitly to keep things sane.**

Regardless of this option, filters can be applied on a property only if:

- the property exists
- the value is supported (ex: `asc` or `desc` for the order filters).

It means that the filter will be **silently** ignored if the property:

- it does not exist
- it is not enabled
- has an invalid value

## Decorate a Doctrine filter using Symfony

A filter that implements the `ApiPlatform\Doctrine\Common\Filter\PropertyAwareFilterInterface`
interface can be decorated:

> [!NOTE] Since API Platform 5.0, `PropertyAwareFilterInterface` declares both
> `setProperties(array $properties): void` and `getProperties(): ?array` (the getter was previously
> commented out on the interface and only enforced by convention). A class implementing the
> interface directly must now implement both methods, or a fatal error is raised. `getProperties()`
> returns the property map currently configured on the filter, or `null` when the filter is not
> restricted to specific properties (it then applies to all of them).

```php
namespace App\Doctrine\Filter;

use ApiPlatform\Doctrine\Common\Filter\PropertyAwareFilterInterface;
use ApiPlatform\Doctrine\Orm\Filter\FilterInterface;
use ApiPlatform\Doctrine\Orm\Util\QueryNameGeneratorInterface;
use ApiPlatform\Metadata\Operation;
use Doctrine\ORM\QueryBuilder;
use Symfony\Component\DependencyInjection\Attribute\Autowire;

final class SearchTextAndDateFilter implements FilterInterface, PropertyAwareFilterInterface
{
    public function __construct(#[Autowire('@api_platform.doctrine.orm.search_filter.instance')] readonly FilterInterface $searchFilter, #[Autowire('@api_platform.doctrine.orm.date_filter.instance')] readonly FilterInterface $dateFilter, protected ?array $properties = null, private array $dateFilterProperties = [], private array $searchFilterProperties = [])
    {
    }

    public function setProperties(array $properties): void
    {
        $this->properties = $properties;
    }

    public function getProperties(): ?array
    {
        return $this->properties;
    }

    // This function is only used to hook in documentation generators (supported by Swagger and Hydra)
    public function getDescription(string $resourceClass): array
    {
        if ($this->searchFilter instanceof PropertyAwareFilterInterface) {
            $this->searchFilter->setProperties($this->searchFilterProperties);
        }
        if ($this->dateFilter instanceof PropertyAwareFilterInterface) {
            $this->dateFilter->setProperties($this->dateFilterProperties);
        }

        return array_merge($this->searchFilter->getDescription($resourceClass), $this->dateFilter->getDescription($resourceClass));
    }

    public function apply(QueryBuilder $queryBuilder, QueryNameGeneratorInterface $queryNameGenerator, string $resourceClass, ?Operation $operation = null, array $context = []): void
    {
        if ($this->searchFilter instanceof PropertyAwareFilterInterface) {
            $this->searchFilter->setProperties($this->searchFilterProperties);
        }
        if ($this->dateFilter instanceof PropertyAwareFilterInterface) {
            $this->dateFilter->setProperties($this->dateFilterProperties);
        }

        $this->searchFilter->apply($queryBuilder, $queryNameGenerator, $resourceClass, $operation, $context);
        $this->dateFilter->apply($queryBuilder, $queryNameGenerator, $resourceClass, $operation, $context);
    }
}
```

This can be used with parameters using attributes:

```php
namespace App\Entity;

use ApiPlatform\Metadata\QueryParameter;

#[GetCollection(
    uriTemplate: 'search_filter_parameter{._format}',
    parameters: [
        'searchOnTextAndDate[:property]' => new QueryParameter(filter: 'app_filter_date_and_search'),
    ]
)]
// Note that we link the parameter filter and this filter using the "alias" option:
#[ApiFilter(SearchTextAndDateFilter::class, alias: 'app_filter_date_and_search', properties: ['foo', 'createdAt'], arguments: ['dateFilterProperties' => ['createdAt' => 'exclude_null'], 'searchFilterProperties' => ['foo' => 'exact']])]
#[ORM\Entity]
class SearchFilterParameter
{
    /**
     * @var int The id
     */
    #[ORM\Column(type: 'integer')]
    #[ORM\Id]
    #[ORM\GeneratedValue(strategy: 'AUTO')]
    private ?int $id = null;
    #[ORM\Column(type: 'string')]
    private string $foo = '';

    #[ORM\Column(type: 'datetime_immutable', nullable: true)]
    private ?\DateTimeImmutable $createdAt = null;

    public function getId(): ?int
    {
        return $this->id;
    }

    public function getFoo(): string
    {
        return $this->foo;
    }

    public function setFoo(string $foo): void
    {
        $this->foo = $foo;
    }

    public function getCreatedAt(): ?\DateTimeImmutable
    {
        return $this->createdAt;
    }

    public function setCreatedAt(\DateTimeImmutable $createdAt): void
    {
        $this->createdAt = $createdAt;
    }
}
```

## Using Doctrine ORM Filters

Doctrine ORM features
[a filter system](https://www.doctrine-project.org/projects/doctrine-orm/en/current/reference/filters.html)
that allows the developer to add SQL to the conditional clauses of queries, regardless of the place
where the SQL is generated (for e.g., from a DQL query, or by loading associated entities). These
are applied to collections and items and therefore are incredibly useful.

The following information, specific to Doctrine filters in Symfony, is based upon
[a great article posted on Michaël Perrin's blog](https://www.michaelperrin.fr/blog/2014/12/doctrine-filters).

Suppose we have a `User` entity and an `Order` entity related to the `User` one. A user should only
see his orders and no one else's.

```php
<?php
// api/src/Entity/User.php
namespace App\Entity;

use ApiPlatform\Metadata\ApiResource;

#[ApiResource]
class User
{
    // ...
}
```

```php
<?php
// api/src/Entity/Order.php
namespace App\Entity;

use ApiPlatform\Metadata\ApiResource;
use Doctrine\ORM\Mapping as ORM;

#[ApiResource]
class Order
{
    // ...

    #[ORM\ManyToOne(User::class)]
    #[ORM\JoinColumn(name: 'user_id', referencedColumnName: 'id')]
    public User $user;

    // ...
}
```

The whole idea is that any query on the order table should add a `WHERE user_id = :user_id`
condition.

Start by creating a custom attribute to mark restricted entities:

```php
<?php
// api/src/Attribute/UserAware.php

namespace App\Attribute;

use Attribute;

#[Attribute(Attribute::TARGET_CLASS)]
final class UserAware
{
    public $userFieldName;
}
```

Then, let's mark the `Order` entity as a "user aware" entity.

```php
<?php
// api/src/Entity/Order.php
namespace App\Entity;

use App\Attribute\UserAware;

#[UserAware(userFieldName: "user_id")]
class Order {
    // ...
}
```

Now, create a Doctrine filter class:

```php
<?php
// api/src/Filter/UserFilter.php

namespace App\Filter;

use App\Attribute\UserAware;
use Doctrine\ORM\Mapping\ClassMetadata;
use Doctrine\ORM\Query\Filter\SQLFilter;

final class UserFilter extends SQLFilter
{
    public function addFilterConstraint(ClassMetadata $targetEntity, $targetTableAlias): string
    {
        // The Doctrine filter is called for any query on any entity
        // Check if the current entity is "user aware" (marked with an attribute)
        $userAware = $targetEntity->getReflectionClass()->getAttributes(UserAware::class)[0] ?? null;

        $fieldName = $userAware?->getArguments()['userFieldName'] ?? null;
        if ($fieldName === '' || is_null($fieldName)) {
            return '';
        }

        try {
            // Don't worry, getParameter automatically escapes parameters
            $userId = $this->getParameter('id');
        } catch (\InvalidArgumentException $e) {
            // No user ID has been defined
            return '';
        }

        if (empty($fieldName) || empty($userId)) {
            return '';
        }

        return sprintf('%s.%s = %s', $targetTableAlias, $fieldName, $userId);
    }
}
```

Now, we must configure the Doctrine filter.

```yaml
# api/config/packages/api_platform.yaml
doctrine:
    orm:
        filters:
            user_filter:
                class: App\Filter\UserFilter
                enabled: true
```

Done: Doctrine will automatically filter all `UserAware`entities!

## Creating Custom Doctrine ORM Filters

Doctrine ORM filters have access to the context created from the HTTP request and to the
`QueryBuilder` instance used to retrieve data from the database. They are only applied to
collections. If you want to deal with the DQL query generated to retrieve items,
[extensions](extensions.md) are the way to go.

A Doctrine ORM filter is basically a class implementing the
`ApiPlatform\Doctrine\Orm\Filter\FilterInterface`.

For `MongoDB (ODM)` filters, please refer to
[Creating Custom Doctrine ODM Filters documentation](#creating-custom-doctrine-mongodb-odm-filters).

### Creating Custom Doctrine ORM Filters With The New Syntax (API Platform >= 4.2)

Advantages of the new approach:

- Simplicity: No more need to extend `AbstractFilter`. A simple implementation of `FilterInterface`
  is all it takes.
- Clarity and Code Quality: The logic is more direct and decoupled.
- Tooling: A make command is available to generate all the boilerplate code.

#### Generating the Filter ORM Skeleton

To get started, API Platform includes a very handy make command to generate the basic structure of
an ORM filter:

```console
bin/console make:filter orm
```

Then, provide the name of your filter, for example `MonthFilter`, or pass it directly as an
argument:

```console
make:filter orm MyCustomFilter
```

You will get a file at `api/src/Filter/MonthFilter.php` with the following content:

```php
<?php
// api/src/Filter/MonthFilter.php

declare(strict_types=1);

namespace App\Filter;

use ApiPlatform\Doctrine\Orm\Filter\FilterInterface;
use ApiPlatform\Doctrine\Orm\Util\QueryNameGeneratorInterface;
use ApiPlatform\Metadata\BackwardCompatibleFilterDescriptionTrait;
use ApiPlatform\Metadata\Operation;
use Doctrine\ORM\QueryBuilder;

class MyCustomFilter implements FilterInterface
{
    use BackwardCompatibleFilterDescriptionTrait; // Here for backward compatibility, keep it until 6.0.

    public function apply(QueryBuilder $queryBuilder, QueryNameGeneratorInterface $queryNameGenerator, string $resourceClass, ?Operation $operation = null, array $context = []): void
    {
        // Retrieve the parameter and it's value
        // $parameter = $context['parameter'];
        // $value = $parameter->getValue();

        // Retrieve the property
        // $property = $parameter->getProperty();

        // Retrieve alias and parameter name
        // $alias = $queryBuilder->getRootAliases()[0];
        // $parameterName = $queryNameGenerator->generateParameterName($property);

        // TODO: make your awesome query using the $queryBuilder
        // $queryBuilder->
    }
}
```

`BackwardCompatibleFilterDescriptionTrait` supplies a `getDescription()` method that returns an
empty array, satisfying the legacy `FilterInterface::getDescription()` requirement without you
having to implement it by hand. It lets a custom filter keep working with the deprecated filter
chain while you migrate it to `#[QueryParameter]`, and it will be removed in API Platform 6.0
together with `getDescription()` itself.

#### Implementing a Custom ORM Filter

Let's create a concrete filter that allows fetching entities based on the month of a date field (for
e.g., `createdAt`).

The goal is to be able to call a URL like `GET /invoices?createdAtMonth=7` to get all invoices
created in July.

Here is the complete and corrected code for the filter:

```php
<?php
// api/src/Filter/MonthFilter.php

declare(strict_types=1);

namespace App\Filter;

use ApiPlatform\Doctrine\Orm\Filter\FilterInterface;
use ApiPlatform\Doctrine\Orm\Util\QueryNameGeneratorInterface;
use ApiPlatform\Metadata\BackwardCompatibleFilterDescriptionTrait;
use ApiPlatform\Metadata\Operation;
use Doctrine\ORM\QueryBuilder;

class MonthFilter implements FilterInterface
{
    use BackwardCompatibleFilterDescriptionTrait; // Here for backward compatibility, keep it until 6.0.

    public function apply(QueryBuilder $queryBuilder, QueryNameGeneratorInterface $queryNameGenerator, string $resourceClass, ?Operation $operation = null, array $context = []): void
    {
        $parameter = $context['parameter'];
        $monthValue = $parameter->getValue();

        $parameterName = $queryNameGenerator->generateParameterName($property);
        $alias = $queryBuilder->getRootAliases()[0];

        $queryBuilder
            ->andWhere(sprintf('MONTH(%s.%s) = :%s', $alias, $property, $parameterName))
            ->setParameter($parameterName, $monthValue);
    }
}
```

Now that the filter is created, it must be associated with an API resource. We use the
`QueryParameter` object on a `#[GetCollection]` operation attribute for this. For other syntax
please refer to [this documentation](#introduction).

```php
<?php

// src/ApiResource/Invoice.php

namespace App\ApiResource;

use ApiPlatform\Metadata\QueryParameter;
use App\Filters\MonthFilter;

#[GetCollection(
    parameters: [
        'createdAtMonth' => new QueryParameter(
            filter: new MonthFilter(),
            property: 'createdAt'
        ),
    ]
)]
class Invoice
{
    // ...
}
```

And that's it! ✅

Your filter is operational.

A request like `GET /invoices?createdAtMonth=7` will now correctly return the invoices from July!

#### Adding Custom Filter ORM Validation And A Better Typing

Currently, our filter accepts any value, like `createdAtMonth=99` or `createdAtMonth=foo`, which
could cause errors. To validate inputs and ensure the correct type, we can implement the
`JsonSchemaFilterInterface`.

This allows delegating validation to API Platform, respecting the
[SOLID Principles](https://en.wikipedia.org/wiki/SOLID).

> [!NOTE] Even with our internal systems, some additional **manual validation** is needed to ensure
> greater accuracy. However, we already take care of a lot of these validations for you.
>
> You can see how this works directly in our code components:
>
> - The `ParameterValidatorProvider` for **Symfony** can be found
>   [in the Symfony ParameterValidatorProvider.php file](https://github.com/api-platform/core/blob/c9692b509d5b641104addbadb349b9bcab83e251/src/Symfony/Validator/State/ParameterValidatorProvider.php).
> - The `ParameterValidatorProvider` for **Laravel** is located
>   [in the Laravel ParameterValidatorProvider.php file](https://github.com/api-platform/core/blob/c9692b509d5b641104addbadb349b9bcab83e251/src/Laravel/State/ParameterValidatorProvider.php).
>
> Additionally, we filter out empty values within our `ParameterExtension` classes. For instance,
> the **Doctrine ORM** `ParameterExtension`
> [handles this filtering here](https://github.com/api-platform/core/blob/c9692b509d5b641104addbadb349b9bcab83e251/src/Doctrine/Orm/Extension/ParameterExtension.php#L51C13-L53C14).

```php
<?php

// api/src/Filters/MonthFilter.php
namespace App\Filters;

use ApiPlatform\Metadata\JsonSchemaFilterInterface;
// ...

final class MonthFilter implements FilterInterface, JsonSchemaFilterInterface
{
    public function apply(...): void {}

    public function getSchema(Parameter $parameter): array
    {
        return [
            'type' => 'integer',

            // <=> Symfony\Component\Validator\Constraints\Range
            'minimum' => 1,
            'maximum' => 12,
        ];
    }
}
```

With this code, under the hood, API Platform automatically adds a
[Symfony Range constraint](https://symfony.com/doc/current/reference/constraints/Range.html). This
ensures the parameter only accepts values between `1` and `12` (inclusive), which is exactly what we
need.

This approach offers two key benefits:

- Automatic Validation: It rejects other data types and invalid values, so you get an integer
  directly.
- Simplified Logic: You can retrieve the value with `$monthValue = $parameter->getValue();` knowing
  it's already a
- validated integer.

This means you **don't have to add custom validation to your filter class, entity, or model**. The
validation is handled for you, making your code cleaner and more efficient.

> [!TIP] For a complete list of constraints, see the
> [complete OpenApi format in the documentation](../core/filters.md#from-openapi-definition).

### Documenting the ORM Filter (OpenAPI)

#### The Simple Method (for scalar types) On A Custom ORM Filter

If your filter expects a simple type (`int`, `string`, `bool`, or arrays of these types), the
quickest way is to use the `OpenApiFilterTrait`.

```php
<?php

// api/src/Filters/MonthFilter.php
namespace App\Filters;

use ApiPlatform\Metadata\JsonSchemaFilterInterface;
use ApiPlatform\Doctrine\Common\Filter\OpenApiFilterTrait;
use ApiPlatform\Metadata\OpenApiParameterFilterInterface;
// ...

final class MonthFilter implements FilterInterface, JsonSchemaFilterInterface, OpenApiParameterFilterInterface
{
    use OpenApiFilterTrait;

   // ...
}
```

That's all! The trait takes care of generating the corresponding OpenAPI documentation. 🚀

#### The Custom Method to Documenting the ORM Filter (OpenAPI)

If your filter expects more complex data (an object, a specific format), you must implement the
`getOpenApiParameters` method manually.

```php
<?php

// api/src/Filter/MyComplexFilter.php

namespace App\Filter;

use ApiPlatform\OpenApi\Model\Parameter as OpenApiParameter;
use ApiPlatform\Metadata\OpenApiParameterFilterInterface;
use ApiPlatform\Metadata\Parameter;

final class MyComplexFilter implements FilterInterface, OpenApiParameterFilterInterface
{
   public function apply(...): void {}

    /**
     * @return array<OpenApiParameter>
     */
    public function getOpenApiParameters(Parameter $parameter): array
    {
        // Example for a filter that expects an array of values
        // like ?myParam[key1]=value1&myParam[key2]=value2
        return [
            new OpenApiParameter(
                name: $parameter->getKey(),
                in: 'query',
                description: 'A custom filter for complex objects.',
                style: 'deepObject',
                explode: true
            )
        ];
    }
}
```

## Creating Custom Doctrine MongoDB ODM Filters

For `Doctrine ORM` filters, please refer to
[Creating Custom Doctrine ORM Filters documentation](#creating-custom-doctrine-orm-filters).

Doctrine MongoDB ODM filters have access to the context created from the HTTP request and to the
[aggregation builder](https://www.doctrine-project.org/projects/doctrine-mongodb-odm/en/current/reference/aggregation-builder.html)
instance used to retrieve data from the database and to execute
[complex operations on data](https://docs.mongodb.com/manual/aggregation/). They are only applied to
collections. If you want to deal with the aggregation pipeline generated to retrieve items,
[extensions](extensions.md) are the way to go.

A Doctrine MongoDB ODM filter is basically a class implementing the
`ApiPlatform\Doctrine\Odm\Filter\FilterInterface`.

### Creating Custom Doctrine ODM Filters With The New Syntax (API Platform >= 4.2)

Advantages of the new approach:

- Simplicity: No more need to extend `AbstractFilter`. A simple implementation of `FilterInterface`
  is all it takes.
- Clarity and Code Quality: The logic is more direct and decoupled.
- Tooling: A make command is available to generate all the boilerplate code.

#### Generating the Filter ODM Skeleton

To get started, API Platform includes a very handy make command to generate the basic structure of
an ODM filter:

```console
bin/console make:filter odm
```

Then, provide the name of your filter, for example `MonthFilter`, or pass it directly as an
argument:

```console
make:filter orm MyCustomFilter
```

You will get a file at `api/src/Filter/MonthFilter.php` with the following content:

```php
<?php
// api/src/Filter/MonthFilter.php

declare(strict_types=1);

namespace App\Filter;

use ApiPlatform\Doctrine\Odm\Filter\FilterInterface;
use ApiPlatform\Metadata\BackwardCompatibleFilterDescriptionTrait;
use ApiPlatform\Metadata\Operation;
use Doctrine\ODM\MongoDB\Aggregation\Builder;

class MonthFilter implements FilterInterface
{
    use BackwardCompatibleFilterDescriptionTrait; // Here for backward compatibility, keep it until 6.0.

    public function apply(Builder $aggregationBuilder, string $resourceClass, ?Operation $operation = null, array &$context = []): void
    {
        // Retrieve the parameter and it's value
        // $parameter = $context['parameter'];
        // $value = $parameter->getValue();

        // Retrieve the property
        // $property = $parameter->getProperty();

        // TODO: make your awesome query using the $aggregationBuilder
        // $aggregationBuilder->
    }
}
```

#### Implementing a Custom ODM Filter

Let's create a concrete filter that allows fetching entities based on the month of a date field (for
e.g., `createdAt`).

The goal is to be able to call a URL like `GET /invoices?createdAtMonth=7` to get all invoices
created in July.

Here is the complete and corrected code for the filter:

```php
<?php
// api/src/Filter/MonthFilter.php

declare(strict_types=1);

namespace App\Filter;

use ApiPlatform\Doctrine\Odm\Filter\FilterInterface;
use ApiPlatform\Metadata\BackwardCompatibleFilterDescriptionTrait;
use ApiPlatform\Metadata\Operation;
use Doctrine\ODM\MongoDB\Aggregation\Builder;

class MonthFilter implements FilterInterface
{
    use BackwardCompatibleFilterDescriptionTrait; // Here for backward compatibility, keep it until 6.0.

    public function apply(Builder $aggregationBuilder, string $resourceClass, ?Operation $operation = null, array &$context = []): void
    {
        $parameter = $context['parameter'];
        $value = $parameter->getValue();

        $property = $parameter->getProperty();

        $aggregationBuilder->match(
            $aggregationBuilder->expr()->operator('$expr', [
                '$eq' => [
                    ['$month' => '$' . $property],
                    $monthValue
                ]
            ])
        );
    }
}
```

Now that the filter is created, it must be associated with an API resource. We use the
`QueryParameter` object on a `#[GetCollection]` operation attribute for this. For other syntax
please refer to [this documentation](#introduction).

```php
<?php

// src/ApiResource/Invoice.php

namespace App\ApiResource;

use ApiPlatform\Metadata\QueryParameter;
use App\Filters\MonthFilter;

#[GetCollection(
    parameters: [
        'createdAtMonth' => new QueryParameter(
            filter: new MonthFilter(),
            property: 'createdAt'
        ),
    ]
)]
class Invoice
{
    // ...
}
```

And that's it! ✅

Your filter is operational.

A request like `GET /invoices?createdAtMonth=7` will now correctly return the invoices from July!

#### Adding Custom Filter ODM Validation And A Better Typing

Currently, our filter accepts any value, like `createdAtMonth=99` or `createdAtMonth=foo`, which
could cause errors. To validate inputs and ensure the correct type, we can implement the
`JsonSchemaFilterInterface`.

This allows delegating validation to API Platform, respecting the
[SOLID Principles](https://en.wikipedia.org/wiki/SOLID).

> [!NOTE] Even with our internal systems, some additional **manual validation** is needed to ensure
> greater accuracy. However, we already take care of a lot of these validations for you.
>
> You can see how this works directly in our code components:
>
> - The `ParameterValidatorProvider` for **Symfony** can be found
>   [in the Symfony ParameterValidatorProvider.php file](https://github.com/api-platform/core/blob/c9692b509d5b641104addbadb349b9bcab83e251/src/Symfony/Validator/State/ParameterValidatorProvider.php).
> - The `ParameterValidatorProvider` for **Laravel** is located
>   [in the Laravel ParameterValidatorProvider.php file](https://github.com/api-platform/core/blob/c9692b509d5b641104addbadb349b9bcab83e251/src/Laravel/State/ParameterValidatorProvider.php).
>
> Additionally, we filter out empty values within our `ParameterExtension` classes. For instance,
> the **Doctrine ODM** `ParameterExtension`
> [handles this filtering here](https://github.com/api-platform/core/blob/c9692b509d5b641104addbadb349b9bcab83e251/src/Doctrine/Odm/Extension/ParameterExtension.php#L50-L52).

```php
<?php

// api/src/Filters/MonthFilter.php
namespace App\Filters;

use ApiPlatform\Metadata\JsonSchemaFilterInterface;
// ...

final class MonthFilter implements FilterInterface, JsonSchemaFilterInterface
{
    public function apply(...): void {}

    public function getSchema(Parameter $parameter): array
    {
        return [
            'type' => 'integer',

            // <=> Symfony\Component\Validator\Constraints\Range
            'minimum' => 1,
            'maximum' => 12,
        ];
    }
}
```

With this code, under the hood, API Platform automatically adds a
[Symfony Range constraint](https://symfony.com/doc/current/reference/constraints/Range.html). This
ensures the parameter only accepts values between `1` and `12` (inclusive), which is exactly what we
need.

This approach offers two key benefits:

- Automatic Validation: It rejects other data types and invalid values, so you get an integer
  directly.
- Simplified Logic: You can retrieve the value with `$monthValue = $parameter->getValue();` knowing
  it's already a
- validated integer.

This means you **don't have to add custom validation to your filter class, entity, or model**. The
validation is handled for you, making your code cleaner and more efficient.

> [!TIP] For a complete list of constraints, see the
> [full OpenApi format in the documentation](../core/filters.md#from-openapi-definition).

### Documenting the ODM Filter (OpenAPI)

#### The Simple Method (for scalar types) On A Custom ODM Filter

If your filter expects a simple type (`int`, `string`, `bool`, or arrays of these types), the
quickest way is to use the `OpenApiFilterTrait`.

```php
<?php

// api/src/Filters/MonthFilter.php
namespace App\Filters;

use ApiPlatform\Metadata\JsonSchemaFilterInterface;
use ApiPlatform\Doctrine\Common\Filter\OpenApiFilterTrait;
use ApiPlatform\Metadata\OpenApiParameterFilterInterface;
// ...

final class MonthFilter implements FilterInterface, JsonSchemaFilterInterface, OpenApiParameterFilterInterface
{
    use OpenApiFilterTrait;

   // ...
}
```

That's all! The trait takes care of generating the corresponding OpenAPI documentation. 🚀

#### The Custom Method to Documenting the Filter (OpenAPI) On A Custom ODM Filter

If your filter expects more complex data (an object, a specific format), you must implement the
`getOpenApiParameters` method manually.

```php
<?php

// api/src/Filter/MyComplexFilter.php

namespace App\Filter;

use ApiPlatform\OpenApi\Model\Parameter as OpenApiParameter;
use ApiPlatform\Metadata\OpenApiParameterFilterInterface;
use ApiPlatform\Metadata\Parameter;

final class MyComplexFilter implements FilterInterface, OpenApiParameterFilterInterface
{
   public function apply(...): void {}

    /**
     * @return array<OpenApiParameter>
     */
    public function getOpenApiParameters(Parameter $parameter): array
    {
        // Example for a filter that expects an array of values
        // like ?myParam[key1]=value1&myParam[key2]=value2
        return [
            new OpenApiParameter(
                name: $parameter->getKey(),
                in: 'query',
                description: 'A custom filter for complex objects.',
                style: 'deepObject',
                explode: true
            )
        ];
    }
}
```
