
# Price Metrics

*This model accepts additional fields of type array.*

## Structure

`PriceMetrics`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `symbol` | `?string` | Optional | Symbol of the company. | getSymbol(): ?string | setSymbol(?string symbol): void |
| `atDate` | `?string` | Optional | Data date. | getAtDate(): ?string | setAtDate(?string atDate): void |
| `data` | `?array` | Optional | - | getData(): ?array | setData(?array data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\PriceMetricsBuilder;
use FinnhubApiLib\ApiHelper;

$priceMetrics = PriceMetricsBuilder::init()
    ->symbol('symbol0')
    ->atDate('atDate4')
    ->data(ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

