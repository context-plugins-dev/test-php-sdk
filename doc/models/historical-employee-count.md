
# Historical Employee Count

*This model accepts additional fields of type array.*

## Structure

`HistoricalEmployeeCount`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `data` | [`?(EmployeeCount[])`](../../doc/models/employee-count.md) | Optional | Array of market data. | getData(): ?array | setData(?array data): void |
| `symbol` | `?string` | Optional | Symbol | getSymbol(): ?string | setSymbol(?string symbol): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\HistoricalEmployeeCountBuilder;
use FinnhubApiLib\Models\Builders\EmployeeCountBuilder;
use FinnhubApiLib\ApiHelper;

$historicalEmployeeCount = HistoricalEmployeeCountBuilder::init()
    ->data(
        [
            EmployeeCountBuilder::init()
                ->atDate('atDate6')
                ->employee(23.18)
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            EmployeeCountBuilder::init()
                ->atDate('atDate6')
                ->employee(23.18)
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            EmployeeCountBuilder::init()
                ->atDate('atDate6')
                ->employee(23.18)
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->symbol('symbol6')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

