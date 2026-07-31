
# Earnings Estimates Info

*This model accepts additional fields of type array.*

## Structure

`EarningsEstimatesInfo`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `epsAvg` | `?float` | Optional | Average EPS estimates including Finnhub's proprietary estimates. | getEpsAvg(): ?float | setEpsAvg(?float epsAvg): void |
| `epsHigh` | `?float` | Optional | Highest estimate. | getEpsHigh(): ?float | setEpsHigh(?float epsHigh): void |
| `epsLow` | `?float` | Optional | Lowest estimate. | getEpsLow(): ?float | setEpsLow(?float epsLow): void |
| `numberAnalysts` | `?int` | Optional | Number of Analysts. | getNumberAnalysts(): ?int | setNumberAnalysts(?int numberAnalysts): void |
| `period` | `?DateTime` | Optional | Period. | getPeriod(): ?\DateTime | setPeriod(?\DateTime period): void |
| `year` | `?int` | Optional | Fiscal year. | getYear(): ?int | setYear(?int year): void |
| `quarter` | `?int` | Optional | Fiscal quarter. | getQuarter(): ?int | setQuarter(?int quarter): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\EarningsEstimatesInfoBuilder;
use FinnhubApiLib\Utils\DateTimeHelper;
use FinnhubApiLib\ApiHelper;

$earningsEstimatesInfo = EarningsEstimatesInfoBuilder::init()
    ->epsAvg(32.46)
    ->epsHigh(18.86)
    ->epsLow(8.94)
    ->numberAnalysts(68)
    ->period(DateTimeHelper::fromSimpleDate('2016-03-13'))
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

