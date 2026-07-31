
# Airline Price Index

*This model accepts additional fields of type array.*

## Structure

`AirlinePriceIndex`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `date` | `?string` | Optional | Date | getDate(): ?string | setDate(?string date): void |
| `priceIndex` | `?float` | Optional | Price Index | getPriceIndex(): ?float | setPriceIndex(?float priceIndex): void |
| `dailyAvgPrice` | `?float` | Optional | Daily average ticket price. | getDailyAvgPrice(): ?float | setDailyAvgPrice(?float dailyAvgPrice): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\AirlinePriceIndexBuilder;
use FinnhubApiLib\ApiHelper;

$airlinePriceIndex = AirlinePriceIndexBuilder::init()
    ->date('date0')
    ->priceIndex(42.46)
    ->dailyAvgPrice(183.5)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

