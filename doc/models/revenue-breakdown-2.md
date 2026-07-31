
# Revenue Breakdown 2

*This model accepts additional fields of type array.*

## Structure

`RevenueBreakdown2`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `symbol` | `?string` | Optional | Symbol | getSymbol(): ?string | setSymbol(?string symbol): void |
| `currency` | `?string` | Optional | currency | getCurrency(): ?string | setCurrency(?string currency): void |
| `data` | `?array` | Optional | Revenue breakdown data. | getData(): ?array | setData(?array data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\RevenueBreakdown2Builder;
use FinnhubApiLib\ApiHelper;

$revenueBreakdown2 = RevenueBreakdown2Builder::init()
    ->symbol('symbol0')
    ->currency('currency8')
    ->data(ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

