
# Indices Historical Constituents

*This model accepts additional fields of type array.*

## Structure

`IndicesHistoricalConstituents`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `symbol` | `?string` | Optional | Index's symbol. | getSymbol(): ?string | setSymbol(?string symbol): void |
| `historicalConstituents` | [`?(IndexHistoricalConstituent[])`](../../doc/models/index-historical-constituent.md) | Optional | Array of historical constituents. | getHistoricalConstituents(): ?array | setHistoricalConstituents(?array historicalConstituents): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\IndicesHistoricalConstituentsBuilder;
use FinnhubApiLib\Models\Builders\IndexHistoricalConstituentBuilder;
use FinnhubApiLib\Utils\DateTimeHelper;
use FinnhubApiLib\ApiHelper;

$indicesHistoricalConstituents = IndicesHistoricalConstituentsBuilder::init()
    ->symbol('symbol4')
    ->historicalConstituents(
        [
            IndexHistoricalConstituentBuilder::init()
                ->symbol('symbol8')
                ->action('action2')
                ->date(DateTimeHelper::fromSimpleDate('2016-03-13'))
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

