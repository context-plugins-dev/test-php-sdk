
# Indices Constituents

*This model accepts additional fields of type array.*

## Structure

`IndicesConstituents`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `symbol` | `?string` | Optional | Index's symbol. | getSymbol(): ?string | setSymbol(?string symbol): void |
| `constituents` | `?(string[])` | Optional | Array of constituents. | getConstituents(): ?array | setConstituents(?array constituents): void |
| `constituentsBreakdown` | [`?(IndicesConstituentsBreakdown[])`](../../doc/models/indices-constituents-breakdown.md) | Optional | Array of constituents' details. | getConstituentsBreakdown(): ?array | setConstituentsBreakdown(?array constituentsBreakdown): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\IndicesConstituentsBuilder;
use FinnhubApiLib\Models\Builders\IndicesConstituentsBreakdownBuilder;
use FinnhubApiLib\ApiHelper;

$indicesConstituents = IndicesConstituentsBuilder::init()
    ->symbol('symbol0')
    ->constituents(
        [
            'constituents9'
        ]
    )
    ->constituentsBreakdown(
        [
            IndicesConstituentsBreakdownBuilder::init()
                ->symbol('symbol2')
                ->name('name0')
                ->isin('isin0')
                ->cusip('cusip8')
                ->shareClassFigi('shareClassFIGI0')
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            IndicesConstituentsBreakdownBuilder::init()
                ->symbol('symbol2')
                ->name('name0')
                ->isin('isin0')
                ->cusip('cusip8')
                ->shareClassFigi('shareClassFIGI0')
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            IndicesConstituentsBreakdownBuilder::init()
                ->symbol('symbol2')
                ->name('name0')
                ->isin('isin0')
                ->cusip('cusip8')
                ->shareClassFigi('shareClassFIGI0')
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

