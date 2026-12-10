# Using Data Transfer Objects (DTOs)

<p class="symfonycasts" align="center"><a href="https://symfonycasts.com/api-platform-extending?cid=apip"><img src="../symfony/images/symfonycasts-player.png" alt="Custom Resources screencast">

Watch the Custom Resources screencast</a></p>

The DTO pattern isolates your public API contract from your internal data model (Entities). This
decoupling allows you to evolve your data structure without breaking the API and provides finer
control over validation and serialization.

In API Platform, [the general design considerations](design.md) recommended pattern is
[DTO](https://en.wikipedia.org/wiki/Data_transfer_object) as a Resource: the class marked with
`#[ApiResource]` is the DTO, effectively becoming the "contract" of your API.

This reference covers these implementation strategies:

- For automated CRUD operations, link a DTO Resource to an Entity:
  [State Options](#1-the-dto-resource-state-options)
- For automated Write operation, use input DTOs with stateOptions:
  [Automated Mapped Inputs](#2-automated-mapped-inputs-and-outputs)
- To understand how `input` and `output` classes are exposed and documented:
  [Input and Output Classes Are Resources](#3-input-and-output-classes-are-resources)
- To return another shape of an existing resource, keeping its IRI and type:
  [Views](#4-views-another-shape-of-a-resource)
- For specific business actions, use input DTOs with custom State Processors :
  [Custom Business Logic](#5-custom-business-logic-custom-processor)

## 1. The DTO Resource (State Options)

> [!WARNING] This is a Symfony only feature in 4.2 and is not working properly without
> symfony/object-mapper:^7.4 or symfony/object-mapper:^8.0

You can map a DTO Resource directly to a Doctrine Entity using stateOptions. This automatically
configures the built-in State Providers and Processors to fetch/persist data using the Entity and
map it to your Resource (DTO) using the Symfony Object Mapper.

The Doctrine `stateOptions` also support a `repositoryMethod` parameter to start the provider query
from a custom repository method. See
[Customizing the Doctrine Query via `repositoryMethod`](state-providers.md#customizing-the-doctrine-query-via-repositorymethod-symfony-only).

> [!WARNING] You must apply the #[Map] attribute to your DTO class. This signals API Platform to use
> the Object Mapper for transforming data between the Entity and the DTO.

### The Entity

First, ensure your entity is a standard Doctrine entity.

```php
// src/Entity/Book.php
namespace App\Entity;

use Doctrine\ORM\Mapping as ORM;
use Symfony\Component\Validator\Constraints as Assert;

#[ORM\Entity]
class Book
{
    #[ORM\Id, ORM\GeneratedValue, ORM\Column]
    public private(set) int $id;

    #[ORM\Column(length: 13)]
    #[Assert\NotBlank, Assert\Isbn]
    public string $isbn;

    #[ORM\Column(length: 255)]
    #[Assert\NotBlank, Assert\Length(max: 255)]
    public string $title;

    #[ORM\Column(length: 255)]
    #[Assert\NotBlank, Assert\Length(max: 255)]
    public string $description;

    #[ORM\Column]
    #[Assert\PositiveOrZero]
    public int $price;
}
```

### The API Resource (Main DTO)

The Resource DTO handles the public representation. We use `#[Map]` to handle differences between
the internal model (title) and the public API (name), as well as value transformations
(`formatPrice`).

```php
// src/Api/Resource/Book.php
namespace App\Api\Resource;

use ApiPlatform\Doctrine\Orm\State\Options;
use ApiPlatform\Metadata\ApiResource;
use App\Entity\Book as BookEntity;
use Symfony\Component\ObjectMapper\Attribute\Map;

#[ApiResource(
    shortName: 'Book',
    // 1. Link this DTO to the Doctrine Entity
    stateOptions: new Options(entityClass: BookEntity::class),
    operations: [ /* ... defined in next sections ... */ ]
)]
#[Map(source: BookEntity::class)]
final class Book
{
    public int $id;

    // 2. Map the Entity 'title' property to the DTO 'name' property
    #[Map(source: 'title')]
    public string $name;

    public string $description;

    public string $isbn;

    // 3. Use a custom static method to transform the price
    #[Map(transform: [self::class, 'formatPrice'])]
    public string $price;

    public static function formatPrice(mixed $price, object $source): int|string
    {
        // Entity (int) -> DTO (string)
        if ($source instanceof BookEntity) {
            return number_format($price / 100, 2).'$';
        }
        // DTO (string) -> Entity (int)
        if ($source instanceof self) {
            return 100 * (int) str_replace('$', '', $price);
        }
        throw new \LogicException(\sprintf('Unexpected "%s" source.', $source::class));
    }
}
```

### Implementation Details: The Object Mapper Magic

Automated mapping relies on three internal classes:
`ApiPlatform\State\Provider\ObjectMapperProvider`,
`ApiPlatform\State\Processor\ObjectMapperInputProcessor`, and
`ApiPlatform\State\Processor\ObjectMapperOutputProcessor`.

These classes act as decorators around the standard Provider/Processor chain. They are activated
when:

- The Object Mapper component is available.
- `stateOptions` are configured with an `entityClass` (or `documentClass` for ODM).
- The Resource (and Entity for writes) classes have the `#[Map]` attribute.

#### How it works internally

**Read (GET):**

The `ObjectMapperProvider` delegates fetching the data to the underlying Doctrine provider (which
returns an Entity). It then uses `$objectMapper->map($entity, $resourceClass)` to transform the
Entity into your DTO Resource, or into the `output` class of the operation when there is one.

**Write (POST/PUT/PATCH):**

The `ObjectMapperInputProcessor` receives the deserialized Input DTO. It uses
`$objectMapper->map($inputDto, $entityClass)` to transform the input into an Entity instance, then
delegates to the underlying Doctrine processor to persist the Entity. Once the Entity is persisted,
the `ObjectMapperOutputProcessor` maps it back to the `output` class of the operation, or to the
Resource class when the operation declares no `output`. A processor that already returns an instance
of the output class is not mapped a second time.

#### Eager Loading Follows the Serialized Shape

When the Object Mapper builds the representation, or when a resource is read through `stateOptions`,
the Doctrine ORM eager loading extension joins the relations that the **serialized shape** exposes
instead of walking the entity:

- embedded relations are joined without needing serialization groups,
- an association renamed with `#[Map(source: '...')]` is followed, including the ones declared on a
  parent class,
- a relation read by a `transform` callable, or hidden by `if`, is not joined,
- `MapCollection` is transparent: the items of the collection are walked.

```php
// src/Api/Resource/Book.php
namespace App\Api\Resource;

use ApiPlatform\Doctrine\Orm\State\Options;
use ApiPlatform\Metadata\ApiResource;
use ApiPlatform\Metadata\Get;
use ApiPlatform\Metadata\GetCollection;
use App\Entity\Book as BookEntity;
use Symfony\Component\ObjectMapper\Attribute\Map;
use Symfony\Component\ObjectMapper\Transform\MapCollection;

#[ApiResource(
    operations: [new GetCollection(), new Get()],
    stateOptions: new Options(entityClass: BookEntity::class),
)]
#[Map(source: BookEntity::class)]
class Book
{
    public int $id;

    public string $title;

    // `writer` is the `author` association of the entity: its country and awards are joined
    #[Map(source: 'author')]
    public Author $writer;

    /** @var list<Review> */
    #[Map(source: 'reviews', transform: MapCollection::class)]
    public array $comments = [];
}
```

With `Accept: application/json`, `GET /books/1` answers with the following JSON and runs a single
query:

```json
{
    "id": 1,
    "title": "Book 1",
    "writer": {
        "name": "Author 1",
        "country": { "name": "Country 1" },
        "awards": [
            { "name": "Award 1-1", "author": null },
            { "name": "Award 1-2", "author": null }
        ]
    },
    "comments": [{ "rating": 1 }, { "rating": 2 }]
}
```

An `output` class declared on the operation drives the joins the same way. An `output` object built
by your own provider is not analyzed: the entity is walked as before.

Two side effects to know when upgrading existing resources:

- these resources get joins they did not get before, so the `max_joins` limit may be reached sooner,
- `fetch_partial` does not narrow the joined relations, they are fully selected.

## 2. Automated Mapped Inputs and Outputs

Ideally, your read and write models should differ. You might want to expose less data in a
collection view (Output DTO) or enforce strict validation during creation/updates (Input DTOs).

### Input DTOs (Write Operations)

For POST and PATCH, we define specific DTOs. The `#[Map(target: BookEntity::class)]` attribute tells
the system to map this DTO onto the Entity class before persistence.

#### CreateBook DTO

```php
// src/Api/Dto/CreateBook.php
namespace App\Api\Dto;

use App\Entity\Book as BookEntity;
use Symfony\Component\ObjectMapper\Attribute\Map;
use Symfony\Component\Validator\Constraints as Assert;

#[Map(target: BookEntity::class)]
final class CreateBook
{
    #[Assert\NotBlank, Assert\Length(max: 255)]
    #[Map(target: 'title')] // Maps 'name' input to 'title' entity field
    public string $name;

    #[Assert\NotBlank, Assert\Length(max: 255)]
    public string $description;

    #[Assert\NotBlank, Assert\Isbn]
    public string $isbn;

    #[Assert\PositiveOrZero]
    public int $price;
}
```

### UpdateBook DTO

```php
<?php
// src/Api/Dto/UpdateBook.php
namespace App\Api\Dto;

use App\Entity\Book as BookEntity;
use Symfony\Component\ObjectMapper\Attribute\Map;
use Symfony\Component\Validator\Constraints as Assert;

#[Map(target: BookEntity::class)]
final class UpdateBook
{
    #[Assert\NotBlank, Assert\Length(max: 255)]
    #[Map(target: 'title')]
    public string $name;

    #[Assert\NotBlank, Assert\Length(max: 255)]
    public string $description;
}
```

#### Output DTO (Collection Read)

For the `GetCollection` operation, we use a lighter DTO that exposes only essential fields.

```php
// src/Api/Dto/BookCollection.php
namespace App\Api\Dto;

use App\Entity\Book as BookEntity;
use Symfony\Component\ObjectMapper\Attribute\Map;

#[Map(source: BookEntity::class)]
final class BookCollection
{
    public int $id;

    #[Map(source: 'title')]
    public string $name;

    public string $isbn;
}
```

#### Wiring it all together in the Resource

In your Book resource, configure the operations to use these classes via input and output.

```php
// src/Api/Resource/Book.php

#[ApiResource(
    stateOptions: new Options(entityClass: BookEntity::class),
    operations: [
        new Get(),
        // Use the specialized Output DTO for collections
        new GetCollection(
            output: BookCollection::class
        ),
        // Use the specialized Input DTO for creation
        new Post(
            input: CreateBook::class
        ),
        // Use the specialized Input DTO for updates
        new Patch(
            input: UpdateBook::class
        ),
    ]
)]
final class Book { /* ... */ }
```

## 3. Input and Output Classes Are Resources

Since API Platform 5.1, the classes you declare as `input` or `output` of a resource, or of one of
its HTTP operations, are collected with the resources. API Platform knows them before the first
request, and treats each of them as a resource with the following characteristics:

- an own short name, the short name of the class, so Hydra documents it and its JSON-LD context is
  `/contexts/{ShortName}` instead of an inline `@context`,
- no route and no identifier taken from an `id` property: it is a
  [blank node](https://www.w3.org/TR/json-ld11/#identifying-blank-nodes),
- an exact match: a subclass of a collected class is not a resource, and `isResourceClass()` is
  `true` for the collected class only.

```php
// src/ApiResource/Book.php
namespace App\ApiResource;

use ApiPlatform\Metadata\ApiProperty;
use ApiPlatform\Metadata\ApiResource;
use ApiPlatform\Metadata\Get;
use ApiPlatform\Metadata\GetCollection;

#[ApiResource(operations: [
    new Get(uriTemplate: '/books/{id}', output: BookOutput::class),
    new GetCollection(uriTemplate: '/books', output: BookOutput::class),
])]
class Book
{
    #[ApiProperty(identifier: true)]
    public ?int $id = null;

    public string $title = '';
}

final class BookOutput
{
    public function __construct(
        #[ApiProperty(identifier: true)]
        public int $id,
        public string $title,
    ) {
    }
}
```

`GET /books/1` returns a `BookOutput`, a resource of its own:

```json
{
    "@context": "/contexts/BookOutput",
    "@id": "/.well-known/genid/114bf4add4f082164789",
    "@type": "BookOutput",
    "id": 1,
    "title": "Dune"
}
```

`/docs.jsonld` lists `BookOutput` as a `hydra:supportedClass`, and `/contexts/BookOutput` defines
its terms. The `@id` of a top-level blank node is a Skolem IRI (`/.well-known/genid/...`) that
changes from one resource to another: it is kept at the top level, only the embedded blank nodes
have no `@id`. In HAL the `self` link is this IRI, and in JSON:API it is the `id` of the resource
object (`data.id`).

> [!NOTE] Classes declared only on `graphQlOperations` are not collected. A plain object that is
> only used as the type of a property is not collected either: it is part of the property metadata,
> not of the resource names.

### Blank Nodes Are Embedded

A resource without identifier and without item operation is a blank node. As it has no IRI that a
client can dereference, a relation to a blank node is embedded in the representation of its owner
and never linked. The embedded object has no `@id`. Given this resource, where `Chair` has no item
operation and no identifier:

```php
// src/ApiResource/FurnitureShowroom.php
namespace App\ApiResource;

use ApiPlatform\Metadata\ApiProperty;
use ApiPlatform\Metadata\Get;

#[Get(uriTemplate: '/furniture_showrooms/{id}')]
class FurnitureShowroom
{
    public ?int $id = null;

    public Chair $chair;

    /** @var Chair[] */
    public array $chairs = [];
}
```

The chair is embedded in every format. With JSON-LD:

```json
{
    "@type": "FurnitureShowroom",
    "chair": { "@type": "Chair", "owner": "alice" },
    "chairs": [
        { "@type": "Chair", "owner": "bob" },
        { "@type": "Chair", "owner": "carol" }
    ]
}
```

With HAL:

```json
{
    "_embedded": {
        "chair": { "owner": "alice" },
        "chairs": [{ "owner": "bob" }, { "owner": "carol" }]
    }
}
```

With JSON:API:

```json
{
    "data": {
        "type": "FurnitureShowroom",
        "attributes": {
            "chair": { "owner": "alice" },
            "chairs": [{ "owner": "bob" }, { "owner": "carol" }]
        }
    }
}
```

The properties that are not related to the chairs are left out of these examples. In HAL, the
relation is in `_embedded` and has no `_links`, nothing is added to the `_links` of the owner. In
JSON:API, the blank node is inlined under `attributes` and not described in `relationships` nor
`included`, since a blank node has no identity to build a resource identifier from. The plain `json`
format has no `@id` to remove, the object is already embedded.

This is decided in the property metadata: for a property targeting a blank node, `readableLink` and
`writableLink` default to `true`, and `genId` defaults to `false`. An explicit value always wins:

```php
use ApiPlatform\Metadata\ApiProperty;

class FurnitureShowroom
{
    // Keep a Skolem IRI as the `@id` of the embedded chair
    #[ApiProperty(genId: true)]
    public ?Chair $labelledChair = null;

    // Opt out of embedding (HAL embeds blank nodes anyway)
    #[ApiProperty(readableLink: false)]
    public ?Chair $unlinkedChair = null;
}
```

A resource that has an identifier but no item operation (a `Table` served by an automatic
`/tables/{id}` route that always answers a 404) is not a blank node, it keeps its IRI, also when it
is embedded with `readableLink: true`.

When denormalizing, a blank node relation is read from an embedded object by default, with the
following rules:

- the nested document is accepted, in JSON-LD, JSON, and JSON:API (under `attributes`),
- an IRI is rejected with a 400 error: `Invalid IRI "/.well-known/genid/abc".`,
- an embedded object that has an `@id` is rejected with a 400 error:
  `No resource associated to "/.well-known/genid/abc".`

A property typed as a subclass of a blank node resource is a blank node too. JSON Schema and OpenAPI
describe the nested object with a `_noid` definition (for instance `Chair.jsonld_noid`) referenced
with `$ref`, instead of an `iri-reference` string, and JSON:API `included` no longer lists blank
nodes. See also
[disabling Skolem IRIs for embedded objects](serialization.md#disabling-skolem-iris-for-embedded-objects).

### Naming Collected Classes

Two collected classes can share the same short name, for instance `App\Dto\Out\Book` and
`App\Dto\Admin\Book`, or a class named like another resource. As `/contexts/{ShortName}` must stay
unique, the first one keeps its name and the next ones are collected as `Book2`, `Book3`, and so on.
API Platform logs a warning that names both classes.

To choose the name yourself, declare the class with an array holding `class` and `name`:

```php
use ApiPlatform\Metadata\ApiResource;
use ApiPlatform\Metadata\Get;
use ApiPlatform\Metadata\GetCollection;
use App\Dto\Admin\Book as AdminBook;
use App\Dto\Out\Book as PublicBook;

#[ApiResource(operations: [
    new Get(output: ['class' => AdminBook::class, 'name' => 'AdminBook']),
    new GetCollection(output: PublicBook::class),
])]
class Book {}
```

### Interfaces, Abstract Classes and Discriminator Maps

An interface is never collected, it would turn every implementation into a resource. The operation
keeps the resource it belongs to as its `returns` type in the Hydra documentation.

An abstract class is collected together with the concrete classes of its serializer
`#[DiscriminatorMap]`:

```php
use Symfony\Component\Serializer\Attribute\DiscriminatorMap;

#[DiscriminatorMap(typeProperty: 'kind', mapping: ['ebook' => Ebook::class])]
abstract class Media
{
    public int $id = 1;
}

final class Ebook extends Media
{
    public string $format = 'epub';
}
```

With `output: Media::class` on an operation, `Ebook` is collected. When the type property of the map
is `@type`, the discriminator value of the concrete class is its `types`.

> [!WARNING] An abstract class declared as `input` or `output` without a `#[DiscriminatorMap]` is
> not collected and triggers a deprecation since API Platform 5.1. It will throw in 6.0: add a map
> listing the concrete classes, or declare a concrete class.

### Write Operations and the Object Mapper

With the Object Mapper, a write operation maps the persisted entity to the `output` class of the
operation, as the read operations do. The following operation answers with a `MappedOutputDto`,
which carries `id` and `name` but no `description`:

```php
// src/ApiResource/MappedResourceWithOutput.php
namespace App\ApiResource;

use ApiPlatform\Doctrine\Orm\State\Options;
use ApiPlatform\Metadata\ApiResource;
use ApiPlatform\Metadata\Get;
use ApiPlatform\Metadata\Patch;
use ApiPlatform\Metadata\Post;
use App\Dto\MappedOutputDto;
use App\Entity\MappedOutputEntity;
use Symfony\Component\ObjectMapper\Attribute\Map;

#[ApiResource(
    stateOptions: new Options(entityClass: MappedOutputEntity::class),
    operations: [
        new Get(),
        new Post(output: MappedOutputDto::class),
        new Patch(output: MappedOutputDto::class, canonicalUriTemplate: '/mapped_resource_with_outputs/{id}{._format}'),
    ],
)]
#[Map(target: MappedOutputEntity::class)]
class MappedResourceWithOutput
{
    #[Map(if: false)]
    public ?int $id = null;

    public ?string $name = null;

    public ?string $description = null;
}
```

The `Location` and `Content-Location` headers are the IRI of the resource the operation acted on:

1. the item IRI of a [view](#4-views-another-shape-of-a-resource), found through its
   `canonicalUriTemplate` or `itemUriTemplate`,
2. else the IRI of another resource, which is not a blank node, returned by the processor,
3. else the IRI of the persisted entity.

A `POST /mapped_resource_with_outputs` therefore answers with
`Location: /mapped_resource_with_outputs/1` (and
`Content-Location: /mapped_resource_with_outputs/1.jsonld`) while its body is the `MappedOutputDto`.
The headers are never the IRI of the collection and never a `/.well-known/genid` IRI. When nothing
identifies the resource, there is no `Location` header.

A processor that returns the output class itself is not mapped a second time.

## 4. Views: Another Shape of a Resource

An output is a **view** when it is another representation of an existing resource. The view has the
`@id` and the `@type` of that resource, not the ones of the output class: the same thing described
with fewer or other properties, which is what serialization groups achieve, without groups.

An operation is a view when it declares the item it stands for with `itemUriTemplate` (available on
`GetCollection` and `Post`) or `canonicalUriTemplate` (available on every HTTP operation and on
`#[ApiResource]`), and when this template resolves to an item operation. API Platform never guesses
it from the URI of the operation: `Post('/books/{id}/discount', output: DiscountResult::class)` is
an item operation whose output is another thing.

```php
// src/ApiResource/Book.php
namespace App\ApiResource;

use ApiPlatform\Metadata\ApiResource;
use ApiPlatform\Metadata\Get;
use ApiPlatform\Metadata\GetCollection;

#[ApiResource(operations: [
    new Get(uriTemplate: '/books/{id}{._format}'),
    new Get(
        uriTemplate: '/books/{id}/summary{._format}',
        canonicalUriTemplate: '/books/{id}{._format}',
        output: BookSummary::class,
    ),
    new GetCollection(
        uriTemplate: '/books{._format}',
        itemUriTemplate: '/books/{id}{._format}',
        output: BookListItem::class,
    ),
])]
final class Book
{
    public int $id;
    public string $title;
    public string $isbn;
}

final class BookSummary
{
    public int $id;
    public string $title;
    public string $excerpt;
}

final class BookListItem
{
    public int $id;
    public string $label;
}
```

`GET /books/1/summary` has the IRI and the type of the `Book`, and the terms of the summary:

```json
{
    "@context": "/contexts/Book",
    "@id": "/books/1",
    "@type": "Book",
    "id": 1,
    "title": "Dune",
    "excerpt": "A beginning is the time for taking the most delicate care."
}
```

The members of `GET /books` are views too, for instance the first one has `"@id": "/books/1"` and
`"@type": "Book"`. In JSON:API the `type` of the resource object is `Book` as well.

The `BookSummary` and `BookListItem` classes are not documented as resources of their own. Hydra
attaches the properties of the view (`excerpt`, `label`) once to the `Book` class, and
`/contexts/Book` defines every term that the view emits. A property that the view does not carry is
absent from its representation. If you need a really different representation, create a DTO and a
resource.

A view can also belong to another resource than the one declaring the operation. This
`GetCollection` of an `Author` resource lists book cards: its members have the IRI and the type of a
`Book`, and the `cardTitle` property is documented on `Book`, not on `Author`:

```php
new GetCollection(
    uriTemplate: '/author_book_cards{._format}',
    itemUriTemplate: '/books/{id}{._format}',
    output: BookCard::class,
),
```

Write operations can be views as well. A `PATCH` declaring `canonicalUriTemplate` answers with the
`@id` and the `@type` of the resource, and the `Location` header of a `POST` with an
`itemUriTemplate` is the item IRI.

### When an Output Is Not a View

An output declared without an item template is not a view: it keeps its own type, it is a blank node
documented as its own class, and it is what the `returns` of the operation points to. This is the
case of the result of a command, for instance:

```php
new Get(uriTemplate: '/books/{id}/report{._format}', output: BookReport::class),
```

The response of this operation has `"@type": "BookReport"`. A `canonicalUriTemplate` set on the
`#[ApiResource]` does not cascade onto an operation whose output differs from the resource: the view
needs its own template on the operation. A template that does not resolve to an operation is
ignored, the output keeps its own type.

> [!NOTE] This replaces the previous advice to declare a second `#[ApiResource]` sharing the same
> entity through `stateOptions` to change the shape of a write response. That approach publishes one
> thing under two types, use a view instead.

### Customizing View Resolution

The resolution is built once from the resource metadata and used for both the documentation and the
serialization. `ApiPlatform\Metadata\Resource\ViewResolverInterface` tells whether an operation is a
view (`getViewOf()`), which item template it uses (`getItemUriTemplate()`), and which views a
resource has (`getViews()`). It is created by
`ApiPlatform\Metadata\Resource\Factory\ViewResolverFactoryInterface`. Both interfaces are public,
the implementations are internal and cached.

## 5. Custom Business Logic (Custom Processor)

For complex business actions (like applying a discount), standard CRUD mapping isn't enough. You
should use a custom Processor paired with a specific Input DTO.

### The Input DTO

This DTO holds the data required for the specific action.

```php
// src/Api/Dto/DiscountBook.php
namespace App\Api\Dto;

use Symfony\Component\Validator\Constraints as Assert;

final class DiscountBook
{
    #[Assert\Range(min: 0, max: 100)]
    public int $percentage;
}
```

### The Processor

The processor handles the business logic. It receives the DiscountBook DTO as $data and the loaded
Entity (retrieved automatically via stateOptions) in the context.

```php
// src/State/DiscountBookProcessor.php
namespace App\State;

use ApiPlatform\Metadata\Operation;
use ApiPlatform\State\ProcessorInterface;
use App\Api\Resource\Book; // The Output Resource
use Symfony\Component\DependencyInjection\Attribute\Autowire;
use Symfony\Component\HttpKernel\Exception\NotFoundHttpException;
use Symfony\Component\ObjectMapper\ObjectMapperInterface;

final readonly class DiscountBookProcessor implements ProcessorInterface
{
    public function __construct(
        // Inject the built-in Doctrine persist processor to handle saving
        #[Autowire(service: 'api_platform.doctrine.orm.state.persist_processor')]
        private ProcessorInterface $persistProcessor,
        private ObjectMapperInterface $objectMapper,
    ) {
    }

    public function process(mixed $data, Operation $operation, array $uriVariables = [], array $context = []): Book
    {
        // 1. Retrieve the Entity loaded by API Platform (via stateOptions)
        if (!$entity = $context['request']->attributes->get('read_data')) {
            throw new NotFoundHttpException('Not Found');
        }

        // 2. Apply Business Logic
        // $data is the validated DiscountBook DTO
        $entity->price = (int) ($entity->price * (1 - $data->percentage / 100));

        // 3. Persist using the inner processor
        $entity = $this->persistProcessor->process($entity, $operation, $uriVariables, $context);

        // 4. Map the updated Entity back to the main Book Resource
        return $this->objectMapper->map($entity, $operation->getClass());
    }
}
```

### Registering the Custom Operation

Finally, register the custom operation in your Book resource.

```php
// src/Api/Resource/Book.php

#[ApiResource(
    operations: [
        // ... standard operations ...
        new Post(
            uriTemplate: '/books/{id}/discount',
            uriVariables: ['id'],
            input: DiscountBook::class,
            processor: DiscountBookProcessor::class,
            status: 200,
        ),
    ]
)]
final class Book { /* ... */ }
```
