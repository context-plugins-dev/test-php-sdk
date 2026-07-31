
# Ocf Estimates Info

*This model accepts additional fields of type array.*

## Structure

`OcfEstimatesInfo`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `ocfAvg` | `?float` | Optional | Average OCF estimates including Finnhub's proprietary estimates. | getOcfAvg(): ?float | setOcfAvg(?float ocfAvg): void |
| `ocfHigh` | `?float` | Optional | Highest estimate. | getOcfHigh(): ?float | setOcfHigh(?float ocfHigh): void |
| `ocfLow` | `?float` | Optional | Lowest estimate. | getOcfLow(): ?float | setOcfLow(?float ocfLow): void |
| `numberAnalysts` | `?int` | Optional | Number of Analysts. | getNumberAnalysts(): ?int | setNumberAnalysts(?int numberAnalysts): void |
| `period` | `?DateTime` | Optional | Period. | getPeriod(): ?\DateTime | setPeriod(?\DateTime period): void |
| `year` | `?int` | Optional | Fiscal year. | getYear(): ?int | setYear(?int year): void |
| `quarter` | `?int` | Optional | Fiscal quarter. | getQuarter(): ?int | setQuarter(?int quarter): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\OcfEstimatesInfoBuilder;
use FinnhubApiLib\Utils\DateTimeHelper;
use FinnhubApiLib\ApiHelper;

$ocfEstimatesInfo = OcfEstimatesInfoBuilder::init()
    ->ocfAvg(119.98)
    ->ocfHigh(204.06)
    ->ocfLow(50.56)
    ->numberAnalysts(134)
    ->period(DateTimeHelper::fromSimpleDate('2016-03-13'))
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

