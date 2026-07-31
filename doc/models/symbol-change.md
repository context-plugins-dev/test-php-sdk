
# Symbol Change

*This model accepts additional fields of type array.*

## Structure

`SymbolChange`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `fromDate` | `?string` | Optional | From date. | getFromDate(): ?string | setFromDate(?string fromDate): void |
| `toDate` | `?string` | Optional | To date. | getToDate(): ?string | setToDate(?string toDate): void |
| `data` | [`?(SymbolChangeInfo[])`](../../doc/models/symbol-change-info.md) | Optional | Array of symbol change events. | getData(): ?array | setData(?array data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\SymbolChangeBuilder;
use FinnhubApiLib\Models\Builders\SymbolChangeInfoBuilder;
use FinnhubApiLib\ApiHelper;

$symbolChange = SymbolChangeBuilder::init()
    ->fromDate('fromDate4')
    ->toDate('toDate4')
    ->data(
        [
            SymbolChangeInfoBuilder::init()
                ->atDate('atDate6')
                ->oldSymbol('oldSymbol2')
                ->newSymbol('newSymbol2')
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            SymbolChangeInfoBuilder::init()
                ->atDate('atDate6')
                ->oldSymbol('oldSymbol2')
                ->newSymbol('newSymbol2')
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

