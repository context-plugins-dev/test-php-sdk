
# Symbol Lookup

*This model accepts additional fields of type array.*

## Structure

`SymbolLookup`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `result` | [`?(SymbolLookupInfo[])`](../../doc/models/symbol-lookup-info.md) | Optional | Array of search results. | getResult(): ?array | setResult(?array result): void |
| `count` | `?int` | Optional | Number of results. | getCount(): ?int | setCount(?int count): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\SymbolLookupBuilder;
use FinnhubApiLib\Models\Builders\SymbolLookupInfoBuilder;
use FinnhubApiLib\ApiHelper;

$symbolLookup = SymbolLookupBuilder::init()
    ->result(
        [
            SymbolLookupInfoBuilder::init()
                ->description('description6')
                ->displaySymbol('displaySymbol4')
                ->symbol('symbol8')
                ->type('type4')
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            SymbolLookupInfoBuilder::init()
                ->description('description6')
                ->displaySymbol('displaySymbol4')
                ->symbol('symbol8')
                ->type('type4')
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->count(168)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

