
# Dps Estimates Info

*This model accepts additional fields of type array.*

## Structure

`DpsEstimatesInfo`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `dpsAvg` | `?float` | Optional | Average DPS estimates including Finnhub's proprietary estimates. | getDpsAvg(): ?float | setDpsAvg(?float dpsAvg): void |
| `dpsHigh` | `?float` | Optional | Highest estimate. | getDpsHigh(): ?float | setDpsHigh(?float dpsHigh): void |
| `dpsLow` | `?float` | Optional | Lowest estimate. | getDpsLow(): ?float | setDpsLow(?float dpsLow): void |
| `numberAnalysts` | `?int` | Optional | Number of Analysts. | getNumberAnalysts(): ?int | setNumberAnalysts(?int numberAnalysts): void |
| `period` | `?DateTime` | Optional | Period. | getPeriod(): ?\DateTime | setPeriod(?\DateTime period): void |
| `year` | `?int` | Optional | Fiscal year. | getYear(): ?int | setYear(?int year): void |
| `quarter` | `?int` | Optional | Fiscal quarter. | getQuarter(): ?int | setQuarter(?int quarter): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\DpsEstimatesInfoBuilder;
use FinnhubApiLib\Utils\DateTimeHelper;
use FinnhubApiLib\ApiHelper;

$dpsEstimatesInfo = DpsEstimatesInfoBuilder::init()
    ->dpsAvg(82.44)
    ->dpsHigh(182.3)
    ->dpsLow(83.42)
    ->numberAnalysts(112)
    ->period(DateTimeHelper::fromSimpleDate('2016-03-13'))
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

