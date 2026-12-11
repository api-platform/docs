# Identifiers

Every item operation has an identifier in its URL. Although this identifier is usually a number, it
can also be an `UUID`, a date, or the type of your choice. To help with your development experience,
we introduced an identifier normalization process.

## Custom Identifier Normalizer

> [!WARNING] This feature is not yet available with Laravel, if you need it please open a Feature
> Request issue! In the following chapter, we're assuming that `App\Uuid` is a project-owned class
> that manages a time-based UUID.

Let's say you have the following class, which is identified by a `UUID` type. In this example,
`UUID` is not a simple string but an object with many attributes.

<code-selector>

```php
<?php
// api/src/ApiResource/Person.php with Symfony
namespace App\ApiResource;

use ApiPlatform\Metadata\ApiProperty;
use ApiPlatform\Metadata\ApiResource;
use App\State\PersonProvider;
use App\Uuid;

#[ApiResource(provider: PersonProvider::class)]
final class Person
{
    #[ApiProperty(identifier: true)]
    public Uuid $code;

    // ...
}
```

```yaml
# api/config/api_platform/resources/Person.yaml
# The YAML syntax is only supported for Symfony
properties:
    App\ApiResource\Person:
        code:
            identifier: true
resource:
    App\ApiResource\Person:
        provider: App\State\PersonProvider
```

```xml
<!-- The XML syntax is only supported for Symfony -->
<properties xmlns="https://api-platform.com/schema/metadata/properties-3.0">
    <property resource="App\ApiResource\Person" name="code" identifier="true"/>
</properties>
<resources xmlns="https://api-platform.com/schema/metadata/resources-3.0">
    <resource class="App\ApiResource\Person" provider="App\State\PersonProvider" />
</resources>
```

</code-selector>

Once registered as an `ApiResource`, having an existing person, it will be accessible through the
following URL: `/people/110e8400-e29b-11d4-a716-446655440000`. Note that the property identifying
our resource is named `code`.

Let's create a `Provider` for the `Person` resource:

```php
<?php
// api/src/State/PersonProvider.php with Symfony

namespace App\State;

use App\ApiResource\Person;
use ApiPlatform\Metadata\Operation;
use ApiPlatform\State\ProviderInterface;
use App\Uuid;

/**
 * @implements ProviderInterface<Person>
 */
final class PersonProvider implements ProviderInterface
{
    public function provide(Operation $operation, array $uriVariables = [], array $context = []): Person
    {
        // Our identifier is:
        // $uriVariables['code']
        // although it's a string, it's not an instance of Uuid and we wanted to retrieve the timestamp of our time-based uuid:
        // $uriVariable['code']->getTimestamp()
    }
}
```

To cover this use case, we need to `transform` the identifier to an instance of our `App\Uuid`
class. This case is covered by an URI variable transformer:

```php
<?php
// api/src/Identifier/UuidUriVariableTransformer.php with Symfony
namespace App\Identifier;

use ApiPlatform\Metadata\UriVariableTransformerInterface;
use ApiPlatform\Exception\InvalidUriVariableException;
use App\Uuid;

final class UuidUriVariableTransformer implements UriVariableTransformerInterface
{
    /**
     * Transforms a uri variable value.
     *
     * @param mixed $value   The uri variable value to transform
     * @param array $types   The guessed type behind the uri variable
     * @param array $context Options available to the transformer
     *
     * @throws InvalidUriVariableException Occurs when the uriVariable could not be transformed
     */
     public function transform($value, array $types, array $context = []): Uuid
     {
        try {
            return Uuid::fromString($value);
        } catch (InvalidUuidStringException $e) {
            throw new InvalidUriVariableException($e->getMessage());
        }
     }

    /**
     * Checks whether the given uri variable is supported for transformation by this transformer.
     *
     * @param mixed $value   The uri variable value to transform
     * @param array $types   The types to which the data should be transformed
     * @param array $context Options available to the transformer
     */
    public function supportsTransformation($value, array $types, array $context = []): bool
    {
        foreach ($types as $type) {
            if (is_a($type, Uuid::class, true)) {
                return true;
            }
        }

        return false;
    }
}
```

Tag this service as an `api_platform.uri_variables.transformer` using one of the configurations
below:

### Tag the Service using Symfony

<code-selector>

```yaml
# api/config/services.yaml
# The YAML syntax is only supported for Symfony

services:
    App\Identifier\UuidUriVariableTransformer:
        tags:
            - { name: api_platform.uri_variables.transformer }
```

```xml
<!-- The XML syntax is only supported for Symfony -->

  <service id="App\Identifier\UuidUriVariableTransformer" class="App\Identifier\UuidUriVariableTransformer" public="false">
      <tag name="api_platform.uri_variables.transformer" />
  </service>
```

</code-selector>

Your `PersonProvider` will now work as expected!

## Decorating the IdentifiersExtractor

The `IdentifiersExtractor` is responsible for extracting identifiers from a resource. By default,
when `\DateTime` objects are used as identifiers, their serialization to `IRI` format is handled by
the `DateTimeUriVariableTransformer`, which internally uses Symfony's `DateTimeNormalizer`. If you
need a custom format, you can decorate the `IdentifiersExtractor`.

Let's say you want to format all `\DateTime` identifiers to `Y-m-d`.

First, create a custom `IdentifiersExtractor` that decorates the original:

```php
<?php
// api/src/Identifier/DateTimeIdentifiersExtractor.php
namespace App\Identifier;

use ApiPlatform\Api\IdentifiersExtractorInterface;
use DateTimeInterface;

final class DateTimeIdentifiersExtractor implements IdentifiersExtractorInterface
{
    public function __construct(private IdentifiersExtractorInterface $decorated)
    {
    }

    /**
     * {@inheritdoc}
     */
    public function getIdentifiersFromItem(object $item, array $options = []): array
    {
        $identifiers = $this->decorated->getIdentifiersFromItem($item, $options);

        foreach ($identifiers as $key => $value) {
            if ($value instanceof DateTimeInterface) {
                $identifiers[$key] = $value->format('Y-m-d');
            }
        }

        return $identifiers;
    }
}
```

Then, configure the service decoration in your `services.yaml`:

<code-selector>

```yaml
# api/config/services.yaml
services:
    App\Identifier\DateTimeIdentifiersExtractor:
        decorates: "api_platform.identifiers.identifiers_extractor"
        arguments: ["@.inner"]
        public: false
```

```xml
<!-- The XML syntax is only supported for Symfony -->
  <service id="App\Identifier\DateTimeIdentifiersExtractor" class="App\Identifier\DateTimeIdentifiersExtractor" public="false">
      <decorate id="api_platform.identifiers.identifiers_extractor" />
      <argument type="service" id="App\Identifier\DateTimeIdentifiersExtractor.inner" />
  </service>
```

</code-selector>

Now, all `\DateTime` identifiers will be formatted as `Y-m-d` in your resource IRIs.

## Changing Identifier in a Doctrine Entity

If your resource is also a Doctrine entity and you want to use another identifier other than the
Doctrine one, you have to unmark it:

```php
<?php
// api/src/Entity/Person.php

namespace App\Entity;

use ApiPlatform\Metadata\ApiProperty;
use ApiPlatform\Metadata\ApiResource;
use App\Uuid;
use Doctrine\ORM\Mapping as ORM;

#[ORM\Entity]
#[ApiResource]
final class Person
{
    #[ORM\Id, ORM\Column, ORM\GeneratedValue]
    #[ApiProperty(identifier: false)]
    private ?int $id = null;

    #[ORM\Column(type: 'uuid', unique: true)]
    #[ApiProperty(identifier: true)]
    public Uuid $code;

    // ...
}
```

## Getting the Identifiers of an IRI

When you have an IRI and only need the identifiers of the item it references, use the
`ApiPlatform\Metadata\UriVariablesFromIriInterface` service. It matches the IRI against the router
and returns the identifiers without calling the state provider, so the item is not loaded.

> [!WARNING] The item is neither loaded nor checked: it may not exist, and no operation security
> runs. This is the same as `IriConverterInterface::getResourceFromIri()` regarding security, but
> without the 404. Use this method as a performance shortcut for IRIs you trust, such as the ones
> generated by your code. An IRI coming from a client is user input: pass `resource_class` in the
> context so an IRI of another resource throws, and load and authorize the item when it matters.

```php
<?php
// api/src/Service/BookReferenceFactory.php with Symfony or app/Services/BookReferenceFactory.php with Laravel
namespace App\Service;

use ApiPlatform\Metadata\Exception\InvalidArgumentException;
use ApiPlatform\Metadata\UriVariablesFromIriInterface;

final class BookReferenceFactory
{
    public function __construct(private readonly UriVariablesFromIriInterface $uriVariablesFromIri)
    {
    }

    public function getBookId(string $iri): ?int
    {
        try {
            // "/books/1" gives ['id' => 1]
            return $this->uriVariablesFromIri->getUriVariablesFromIri($iri)['id'];
        } catch (InvalidArgumentException) {
            // no route matches the IRI, or it references a collection
            return null;
        }
    }
}
```

The returned array is keyed by URI variable name (`['id' => 1]`, or `['companyId' => 1]` for a
subresource) and the values are converted to the type of the identifier. A composite identifier is
split into its parts keyed by identifier name: `/orders/first=1;second=2` gives
`['first' => 1, 'second' => 2]`. Because of that split, the result of a composite identifier can not
be passed back as the `uri_variables` context of `IriConverterInterface::getIriFromResource()`.

Pass an operation as the third argument to make sure the IRI references the expected resource, an
`InvalidArgumentException` is thrown when it does not:

```php
use ApiPlatform\Metadata\Get;
use App\ApiResource\Book;

$uriVariables = $this->uriVariablesFromIri->getUriVariablesFromIri($iri, [], new Get(class: Book::class));
```

## Supported Identifiers

API Platform supports the following identifier types:

- `scalar` (string, integer)
- `\DateTime` (uses the symfony `DateTimeNormalizer` internally, see
  [DateTimeUriVariableTransformer](https://github.com/api-platform/core/blob/main/src/Metadata/UriVariableTransformer/DateTimeUriVariableTransformer.php))
- `\Ramsey\Uuid\Uuid` (see
  [UuidUriVariableTransformer](https://github.com/api-platform/core/blob/main/src/RamseyUuid/UriVariableTransformer/UuidUriVariableTransformer.php))
- `\Symfony\Component\Uid\Ulid` (see
  [UlidUriVariableTransformer](https://github.com/api-platform/core/blob/main/src/Symfony/UriVariableTransformer/UlidUriVariableTransformer.php))
- `\Symfony\Component\Uid\Uuid` (see
  [UuidUriVariableTransformer](https://github.com/api-platform/core/blob/main/src/Symfony/UriVariableTransformer/UuidUriVariableTransformer.php))
- `\Stringable` (essential when using composite identifiers from related resource classes)
