
# Mutual Fund Eet

*This model accepts additional fields of type array.*

## Structure

`MutualFundEet`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `isin` | `?string` | Optional | ISIN. | getIsin(): ?string | setIsin(?string isin): void |
| `data` | `?array` | Optional | - | getData(): ?array | setData(?array data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\MutualFundEetBuilder;
use FinnhubApiLib\ApiHelper;

$mutualFundEet = MutualFundEetBuilder::init()
    ->isin('isin0')
    ->data(ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

