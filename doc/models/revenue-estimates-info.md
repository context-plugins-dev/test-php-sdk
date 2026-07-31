
# Revenue Estimates Info

*This model accepts additional fields of type array.*

## Structure

`RevenueEstimatesInfo`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `revenueAvg` | `?float` | Optional | Average revenue estimates including Finnhub's proprietary estimates. | getRevenueAvg(): ?float | setRevenueAvg(?float revenueAvg): void |
| `revenueHigh` | `?float` | Optional | Highest estimate. | getRevenueHigh(): ?float | setRevenueHigh(?float revenueHigh): void |
| `revenueLow` | `?float` | Optional | Lowest estimate. | getRevenueLow(): ?float | setRevenueLow(?float revenueLow): void |
| `numberAnalysts` | `?int` | Optional | Number of Analysts. | getNumberAnalysts(): ?int | setNumberAnalysts(?int numberAnalysts): void |
| `period` | `?DateTime` | Optional | Period. | getPeriod(): ?\DateTime | setPeriod(?\DateTime period): void |
| `year` | `?int` | Optional | Fiscal year. | getYear(): ?int | setYear(?int year): void |
| `quarter` | `?int` | Optional | Fiscal quarter. | getQuarter(): ?int | setQuarter(?int quarter): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\RevenueEstimatesInfoBuilder;
use FinnhubApiLib\Utils\DateTimeHelper;
use FinnhubApiLib\ApiHelper;

$revenueEstimatesInfo = RevenueEstimatesInfoBuilder::init()
    ->revenueAvg(120.82)
    ->revenueHigh(144.76)
    ->revenueLow(111.74)
    ->numberAnalysts(18)
    ->period(DateTimeHelper::fromSimpleDate('2016-03-13'))
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

