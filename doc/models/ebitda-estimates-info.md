
# Ebitda Estimates Info

*This model accepts additional fields of type array.*

## Structure

`EbitdaEstimatesInfo`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `ebitdaAvg` | `?float` | Optional | Average EBITDA estimates including Finnhub's proprietary estimates. | getEbitdaAvg(): ?float | setEbitdaAvg(?float ebitdaAvg): void |
| `ebitdaHigh` | `?float` | Optional | Highest estimate. | getEbitdaHigh(): ?float | setEbitdaHigh(?float ebitdaHigh): void |
| `ebitdaLow` | `?float` | Optional | Lowest estimate. | getEbitdaLow(): ?float | setEbitdaLow(?float ebitdaLow): void |
| `numberAnalysts` | `?int` | Optional | Number of Analysts. | getNumberAnalysts(): ?int | setNumberAnalysts(?int numberAnalysts): void |
| `period` | `?DateTime` | Optional | Period. | getPeriod(): ?\DateTime | setPeriod(?\DateTime period): void |
| `year` | `?int` | Optional | Fiscal year. | getYear(): ?int | setYear(?int year): void |
| `quarter` | `?int` | Optional | Fiscal quarter. | getQuarter(): ?int | setQuarter(?int quarter): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\EbitdaEstimatesInfoBuilder;
use FinnhubApiLib\Utils\DateTimeHelper;
use FinnhubApiLib\ApiHelper;

$ebitdaEstimatesInfo = EbitdaEstimatesInfoBuilder::init()
    ->ebitdaAvg(240.34)
    ->ebitdaHigh(120.06)
    ->ebitdaLow(100.24)
    ->numberAnalysts(76)
    ->period(DateTimeHelper::fromSimpleDate('2016-03-13'))
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

