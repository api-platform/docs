# Using Data Transfer Objects (DTOs)

<p class="symfonycasts" align="center"><a href="https://symfonycasts.com/api-platform-extending?cid=apip"><img src="../symfony/images/symfonycasts-player.png" alt="Custom Resources screencast">

Watch the Custom Resources screencast</a></p>

This guide shows how to expose a class other than your entity: a DTO. In API Platform, the
[recommended pattern](design.md) is
[DTO as a Resource](https://en.wikipedia.org/wiki/Data_transfer_object): the class marked with
`#[ApiResource]` is the DTO and is the contract of your API.

- To publish an entity through a DTO resource:
  [Expose an Entity Through a DTO Resource](#expose-an-entity-through-a-dto-resource)
- To use other classes for the request body or the response of an operation:
  [Use Different Input and Output Classes per Operation](#use-different-input-and-output-classes-per-operation)
- To return fewer or other properties of an existing resource, keeping its IRI and type:
  [Return a Smaller Shape of a Resource](#return-a-smaller-shape-of-a-resource)
- To return the result of a command:
  [Return the Result of a Command](#return-the-result-of-a-command)
- To nest an object that has no identity:
  [Nest Objects Without Identity](#nest-objects-without-identity)
- When two output classes share a name or an output is abstract:
  [If Two Output Classes Share a Short Name](#if-two-output-classes-share-a-short-name),
  [If the Output Is Abstract](#if-the-output-is-abstract)
- To answer a write operation with the output class:
  [Answer a Write Operation With the Output Class](#answer-a-write-operation-with-the-output-class)
- For a business action: [Run a Custom Business Action](#run-a-custom-business-action)

## Why Input and Output Classes Are Resources

Since API Platform 5.1, the classes declared as `input` or `output` of a resource or of an HTTP
operation are collected with the resources. They are known before the first request, so Hydra
documents them and their JSON-LD context is `/contexts/{ShortName}` instead of an inline `@context`.
The [upgrade guide](upgrade-guide.md#api-platform-51-breaking-changes) lists what changes when you
upgrade.

An output without identity is a
[blank node](https://www.w3.org/TR/json-ld11/#identifying-blank-nodes): it has no URL a client can
fetch. Use it for the result of a command or for an object nested in another one. When the output is
another representation of a resource that has an IRI, use a view: it keeps the `@id` and the `@type`
of that resource and only the properties differ. Use a separate DTO resource when it is another
thing, with its own type.

## Expose an Entity Through a DTO Resource

You want to publish an entity under another shape. Link the DTO resource to the entity with
`stateOptions`. API Platform fetches and persists the entity, and the Symfony Object Mapper converts
it to your resource.

The mapping is active when all of the following are true:

- `symfony/object-mapper` `^7.4 || ^8.0` is installed,
- `stateOptions` has an `entityClass` (Doctrine ORM), a `documentClass` (Doctrine ODM) or a
  `modelClass` (Eloquent),
- the resource class has the `#[Map]` attribute (and the entity has it too for writes).

The example below uses Doctrine ORM. With Laravel, use
`ApiPlatform\Laravel\Eloquent\State\Options(modelClass: ...)` instead of
`ApiPlatform\Doctrine\Orm\State\Options`.

### The Entity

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

### The DTO Resource

`#[Map]` handles the differences between the entity (`title`) and the API (`name`), and transforms
values (`formatPrice`).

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

`GET /books/1` answers with the DTO:

```json
{
    "@context": "/contexts/Book",
    "@id": "/books/1",
    "@type": "Book",
    "id": 1,
    "name": "Dune",
    "description": "A desert planet.",
    "isbn": "9780441172719",
    "price": "12.00$"
}
```

The Doctrine `stateOptions` also support a `repositoryMethod` parameter to start the provider query
from a custom repository method. See
[Customizing the Doctrine Query via `repositoryMethod`](state-providers.md#customizing-the-doctrine-query-via-repositorymethod-symfony-only).

### Map Value Objects With a Transformer Service

A static method is enough for simple conversions. When the mapping needs dependencies, or when your
entity uses value objects, write a transformer service instead. A class implementing
`TransformCallableInterface` is registered as a service and can be referenced by its class name in
`#[Map(transform: ...)]`.

For instance, a `Money` value object embedded in the entity can be exposed as a single string in the
API:

```php
// src/Entity/Money.php
namespace App\Entity;

use Doctrine\ORM\Mapping as ORM;

#[ORM\Embeddable]
final class Money
{
    public function __construct(
        #[ORM\Column]
        public readonly int $amount,
        #[ORM\Column(length: 3)]
        public readonly string $currency,
    ) {
    }
}
```

```php
// src/Entity/Book.php
#[ORM\Embedded]
public Money $price;
```

```php
// src/Api/Transformer/MoneyTransformer.php
namespace App\Api\Transformer;

use App\Entity\Money;
use Symfony\Component\ObjectMapper\TransformCallableInterface;

final class MoneyTransformer implements TransformCallableInterface
{
    public function __invoke(mixed $value, object $source, ?object $target): mixed
    {
        // Entity (Money) -> DTO (string), e.g. "12.50 EUR"
        if ($value instanceof Money) {
            return \sprintf('%.2f %s', $value->amount / 100, $value->currency);
        }

        // DTO (string) -> Entity (Money)
        [$amount, $currency] = explode(' ', $value);

        return new Money((int) round((float) $amount * 100), $currency);
    }
}
```

```php
// src/Api/Resource/Book.php
use App\Api\Transformer\MoneyTransformer;

#[Map(transform: MoneyTransformer::class)]
public string $price;
```

The same transformer is used in both directions: when reading, the provider maps the entity to the
DTO, when writing, the processor maps the DTO back to the entity.

The Object Mapper offers more tools for complex mappings: conditional mapping with `#[Map(if: ...)]`
(to map a property in one direction only for example), mapping nested collections with the
`MapCollection` transformer, or mapping a class to several targets. See the
[Symfony Object Mapper documentation](https://symfony.com/doc/current/object_mapper.html) for the
full reference.

### Eager Loading Follows the Serialized Shape

When a resource is read through `stateOptions` or built by the Object Mapper, the Doctrine ORM eager
loading extension joins the relations that the serialized shape exposes, instead of walking the
entity:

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
by your own provider is not analyzed: the entity is walked as before. These resources get joins they
did not get before, so the `max_joins` limit may be reached sooner. `fetch_partial` does not narrow
the joined relations.

## Use Different Input and Output Classes per Operation

You want a strict payload on creation and update, and a lighter response on the collection. Declare
an `input` or an `output` class on each operation.

For POST and PATCH, `#[Map(target: BookEntity::class)]` tells the Object Mapper to map the DTO onto
the entity before persistence.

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

```php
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

For `GetCollection`, a lighter output exposes only the essential fields:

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

Wire them in the resource:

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

`GET /books` answers with the output class:

```json
{
    "@context": "/contexts/Book",
    "@id": "/books",
    "@type": "hydra:Collection",
    "hydra:totalItems": 1,
    "hydra:member": [
        {
            "@id": "/.well-known/genid/114bf4add4f082164789",
            "@type": "BookCollection",
            "id": 1,
            "name": "Dune",
            "isbn": "9780441172719"
        }
    ]
}
```

Notice that each member is a resource of its own: its `@type` is `BookCollection` and its `@id` is a
`/.well-known/genid/...` IRI, not `/books/1`. `/docs.jsonld` lists `BookCollection` and
`/contexts/BookCollection` defines its terms. The `id` property is serialized like any other
property. It is not the identifier of the output class. To keep `/books/1` as the `@id`, use a
[view](#return-a-smaller-shape-of-a-resource).

## Return a Smaller Shape of a Resource

You want a collection or a sub-route that shows fewer properties of a `Book`, and each item keeps
its IRI and its type. Set `itemUriTemplate` (on `GetCollection` and `Post`) or
`canonicalUriTemplate` (on every HTTP operation and on `#[ApiResource]`) to the item the output
stands for. The operation then returns a view.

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

`GET /books/1/summary` answers with the IRI and the type of the `Book`:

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

Notice that the members of `GET /books` are views too: the first one has `"@id": "/books/1"` and
`"@type": "Book"`. `BookSummary` and `BookListItem` are not documented as resources, Hydra attaches
`excerpt` and `label` to the `Book` class.

A view can belong to another resource than the one declaring the operation. This `GetCollection` of
an `Author` resource lists book cards:

```php
// src/ApiResource/Author.php
new GetCollection(
    uriTemplate: '/author_book_cards{._format}',
    itemUriTemplate: '/books/{id}{._format}',
    output: BookCard::class,
),
```

Its members have the IRI and the type of a `Book`, and the `cardTitle` property of `BookCard` is
documented on `Book`, not on `Author`.

A `PATCH` with a `canonicalUriTemplate` answers with the `@id` and the `@type` of the resource, and
the `Location` header of a `POST` with an `itemUriTemplate` is the item IRI. The template must
resolve to an item operation. API Platform never guesses it from the URI of the operation. If you
need a really different representation, create a DTO resource.

To change how views are resolved, see
[extending view resolution](extending.md#customizing-view-resolution).

## Return the Result of a Command

You want an operation on a book that answers with something that is not a book, such as a report. An
output declared without an item template is not a view: it keeps its own type and is a blank node.

```php
// src/ApiResource/Book.php
new Get(
    uriTemplate: '/books/{id}/report{._format}',
    output: BookReport::class,
    provider: [BookReport::class, 'provide'],
),
```

```php
// src/ApiResource/BookReport.php
namespace App\ApiResource;

use ApiPlatform\Metadata\Operation;

final class BookReport
{
    public int $pages;
    public int $wordCount;

    public static function provide(Operation $operation, array $uriVariables = [], array $context = []): self
    {
        $report = new self();
        $report->pages = 412;
        $report->wordCount = 188000;

        return $report;
    }
}
```

`GET /books/1/report` answers with the report as its own resource:

```json
{
    "@context": "/contexts/BookReport",
    "@id": "/.well-known/genid/3b0b2ed5ab4a2cb0e1a1",
    "@type": "BookReport",
    "pages": 412,
    "wordCount": 188000
}
```

Notice that the type is `BookReport` and that Hydra documents the operation as returning this class.
A `canonicalUriTemplate` set on the `#[ApiResource]` does not apply to an operation whose output
differs from the resource. Set the template on the operation to make it a view.

## Nest Objects Without Identity

You want to embed an object that has no identifier and no item operation, such as a `Chair` of a
showroom. This is a blank node: a client cannot dereference it, so API Platform embeds it in the
representation of its owner, without `@id`.

```php
// src/ApiResource/FurnitureShowroom.php
namespace App\ApiResource;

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

`GET /furniture_showrooms/1` with `Accept: application/ld+json`:

```json
{
    "@context": "/contexts/FurnitureShowroom",
    "@id": "/furniture_showrooms/1",
    "@type": "FurnitureShowroom",
    "id": 1,
    "chair": { "@type": "Chair", "owner": "alice" },
    "chairs": [
        { "@type": "Chair", "owner": "bob" },
        { "@type": "Chair", "owner": "carol" }
    ]
}
```

Notice that the chairs have a `@type` and no `@id`, which is valid for a JSON-LD node object. The
plain `json` format embeds the object too. See how [HAL](hal.md#blank-nodes) and
[JSON:API](jsonapi.md#blank-nodes) show it. To keep a Skolem IRI on a property, or to see how blank
nodes are denormalized, read [blank node relations](serialization.md#blank-node-relations).

### Give a Nested DTO an IRI Without a Public Item Endpoint

A blank node works for an embedded value without its own identity. If a nested DTO has a stable
identifier and participates in a relationship that needs an IRI, declare an internal item operation
on the nested class. The DTO must have an identifier matching the URI variable:

```php
<?php

namespace App\Dto;

use ApiPlatform\Metadata\NotExposed;

#[NotExposed(uriTemplate: '/desks/{id}')]
final class Desk
{
    public int $id;
    public string $location;
}
```

API Platform registers the nested class as a resource and can use the internal route to generate its
IRI. A direct request to that route returns `404`; it is not a public item operation. See
[resources without a standalone item endpoint](jsonapi.md#resources-without-a-standalone-item-endpoint)
for a complete example.

## If Two Output Classes Share a Short Name

`App\Dto\Out\Book` and `App\Dto\Admin\Book` both have the short name `Book`. As
`/contexts/{ShortName}` must stay unique, the first one keeps its name and the next ones are
collected as `Book2`, `Book3`, and so on. A class declared with `#[ApiResource]` always keeps its
short name first, so a collected class named like it is suffixed too. API Platform logs a warning
that names both classes and suggests setting a `name`. To choose the name, declare the class with an
array holding `class` and `name`:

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

## If the Output Is Abstract

An interface is never collected, the operation keeps the resource it belongs to as its `returns`
type. An abstract class is collected together with the concrete classes of its serializer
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

With `output: Media::class` on an operation, `Ebook` is collected. Its `@type` is its short name,
`Ebook`. Only when the `typeProperty` of the map is `@type` is the `@type` the discriminator value
of the concrete class (`ebook`).

> [!WARNING] An abstract class declared as `input` or `output` without a `#[DiscriminatorMap]` is
> not collected and triggers a deprecation since API Platform 5.1. It will throw in 6.0: add a map
> listing the concrete classes, or declare a concrete class.

## Answer a Write Operation With the Output Class

With the Object Mapper, a write operation maps the persisted entity to the `output` class of the
operation, as the read operations do. This `Post` answers with a `MappedOutputDto` that carries `id`
and `name` but no `description`:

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

`POST /mapped_resource_with_outputs` has no item template, so its body is the output class as a
blank node. The `Location` and `Content-Location` headers point to the item
(`Location: /mapped_resource_with_outputs/1`,
`Content-Location: /mapped_resource_with_outputs/1.jsonld`):

```json
{
    "@context": "/contexts/MappedOutputDto",
    "@id": "/.well-known/genid/114bf4add4f082164789",
    "@type": "MappedOutputDto",
    "id": 1,
    "name": "Dune"
}
```

`Location` is never the IRI of the collection nor a `/.well-known/genid` IRI. When nothing
identifies the resource, there is no `Location` header. The `Patch` above is a
[view](#return-a-smaller-shape-of-a-resource): its body has the item `@id` and the type of the
resource. A processor that returns the output class itself is not mapped a second time.

## Run a Custom Business Action

For a business action such as applying a discount, standard CRUD mapping is not enough. Pair a
custom processor with a specific input DTO.

### The Input DTO

This DTO holds the data required for the action.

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

Register the custom operation in your Book resource.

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
