
# Historical Market Cap Data

*This model accepts additional fields of type array.*

## Structure

`HistoricalMarketCapData`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `data` | [`?(MarketCapData[])`](../../doc/models/market-cap-data.md) | Optional | Array of market data. | getData(): ?array | setData(?array data): void |
| `symbol` | `?string` | Optional | Symbol | getSymbol(): ?string | setSymbol(?string symbol): void |
| `currency` | `?string` | Optional | Currency | getCurrency(): ?string | setCurrency(?string currency): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\HistoricalMarketCapDataBuilder;
use FinnhubApiLib\Models\Builders\MarketCapDataBuilder;
use FinnhubApiLib\ApiHelper;

$historicalMarketCapData = HistoricalMarketCapDataBuilder::init()
    ->data(
        [
            MarketCapDataBuilder::init()
                ->atDate('atDate6')
                ->marketCapitalization(43.06)
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            MarketCapDataBuilder::init()
                ->atDate('atDate6')
                ->marketCapitalization(43.06)
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            MarketCapDataBuilder::init()
                ->atDate('atDate6')
                ->marketCapitalization(43.06)
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->symbol('symbol6')
    ->currency('currency4')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

