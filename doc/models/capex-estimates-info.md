
# Capex Estimates Info

*This model accepts additional fields of type array.*

## Structure

`CapexEstimatesInfo`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `capexAvg` | `?float` | Optional | Average capex estimates including Finnhub's proprietary estimates. | getCapexAvg(): ?float | setCapexAvg(?float capexAvg): void |
| `capexHigh` | `?float` | Optional | Highest estimate. | getCapexHigh(): ?float | setCapexHigh(?float capexHigh): void |
| `capexLow` | `?float` | Optional | Lowest estimate. | getCapexLow(): ?float | setCapexLow(?float capexLow): void |
| `numberAnalysts` | `?int` | Optional | Number of Analysts. | getNumberAnalysts(): ?int | setNumberAnalysts(?int numberAnalysts): void |
| `period` | `?DateTime` | Optional | Period. | getPeriod(): ?\DateTime | setPeriod(?\DateTime period): void |
| `year` | `?int` | Optional | Fiscal year. | getYear(): ?int | setYear(?int year): void |
| `quarter` | `?int` | Optional | Fiscal quarter. | getQuarter(): ?int | setQuarter(?int quarter): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\CapexEstimatesInfoBuilder;
use FinnhubApiLib\Utils\DateTimeHelper;
use FinnhubApiLib\ApiHelper;

$capexEstimatesInfo = CapexEstimatesInfoBuilder::init()
    ->capexAvg(6.38)
    ->capexHigh(97.52)
    ->capexLow(6.38)
    ->numberAnalysts(44)
    ->period(DateTimeHelper::fromSimpleDate('2016-03-13'))
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

