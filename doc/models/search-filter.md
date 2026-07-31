
# Search Filter

*This model accepts additional fields of type array.*

## Structure

`SearchFilter`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `?string` | Optional | Filter id, use with respective field in search query body. | getId(): ?string | setId(?string id): void |
| `name` | `?string` | Optional | Display name. | getName(): ?string | setName(?string name): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\SearchFilterBuilder;
use FinnhubApiLib\ApiHelper;

$searchFilter = SearchFilterBuilder::init()
    ->id('id2')
    ->name('name2')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

