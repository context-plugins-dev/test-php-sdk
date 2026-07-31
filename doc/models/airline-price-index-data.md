
# Airline Price Index Data

*This model accepts additional fields of type array.*

## Structure

`AirlinePriceIndexData`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `data` | [`?(AirlinePriceIndex[])`](../../doc/models/airline-price-index.md) | Optional | Array of price index. | getData(): ?array | setData(?array data): void |
| `airline` | `?string` | Optional | Airline name | getAirline(): ?string | setAirline(?string airline): void |
| `from` | `?string` | Optional | From date | getFrom(): ?string | setFrom(?string from): void |
| `to` | `?string` | Optional | To date | getTo(): ?string | setTo(?string to): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\AirlinePriceIndexDataBuilder;
use FinnhubApiLib\Models\Builders\AirlinePriceIndexBuilder;
use FinnhubApiLib\ApiHelper;

$airlinePriceIndexData = AirlinePriceIndexDataBuilder::init()
    ->data(
        [
            AirlinePriceIndexBuilder::init()
                ->date('date6')
                ->priceIndex(151.42)
                ->dailyAvgPrice(36.46)
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            AirlinePriceIndexBuilder::init()
                ->date('date6')
                ->priceIndex(151.42)
                ->dailyAvgPrice(36.46)
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            AirlinePriceIndexBuilder::init()
                ->date('date6')
                ->priceIndex(151.42)
                ->dailyAvgPrice(36.46)
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->airline('airline8')
    ->from('from6')
    ->to('to0')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

