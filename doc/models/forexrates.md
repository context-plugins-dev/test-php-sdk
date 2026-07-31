
# Forexrates

*This model accepts additional fields of type array.*

## Structure

`Forexrates`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `base` | `?string` | Optional | Base currency. | getBase(): ?string | setBase(?string base): void |
| `quote` | `?array` | Optional | - | getQuote(): ?array | setQuote(?array quote): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\ForexratesBuilder;
use FinnhubApiLib\ApiHelper;

$forexrates = ForexratesBuilder::init()
    ->base('base4')
    ->quote(ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

