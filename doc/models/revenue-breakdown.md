
# Revenue Breakdown

*This model accepts additional fields of type array.*

## Structure

`RevenueBreakdown`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `symbol` | `?string` | Optional | Symbol | getSymbol(): ?string | setSymbol(?string symbol): void |
| `cik` | `?string` | Optional | CIK | getCik(): ?string | setCik(?string cik): void |
| `data` | [`?(BreakdownItem[])`](../../doc/models/breakdown-item.md) | Optional | Array of revenue breakdown over multiple periods. | getData(): ?array | setData(?array data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\RevenueBreakdownBuilder;
use FinnhubApiLib\Models\Builders\BreakdownItemBuilder;
use FinnhubApiLib\ApiHelper;

$revenueBreakdown = RevenueBreakdownBuilder::init()
    ->symbol('symbol8')
    ->cik('cik8')
    ->data(
        [
            BreakdownItemBuilder::init()
                ->accessNumber('accessNumber6')
                ->breakdown(ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

