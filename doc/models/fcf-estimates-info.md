
# Fcf Estimates Info

*This model accepts additional fields of type array.*

## Structure

`FcfEstimatesInfo`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `fcfAvg` | `?float` | Optional | Average FCF estimates including Finnhub's proprietary estimates. | getFcfAvg(): ?float | setFcfAvg(?float fcfAvg): void |
| `fcfHigh` | `?float` | Optional | Highest estimate. | getFcfHigh(): ?float | setFcfHigh(?float fcfHigh): void |
| `fcfLow` | `?float` | Optional | Lowest estimate. | getFcfLow(): ?float | setFcfLow(?float fcfLow): void |
| `numberAnalysts` | `?int` | Optional | Number of Analysts. | getNumberAnalysts(): ?int | setNumberAnalysts(?int numberAnalysts): void |
| `period` | `?DateTime` | Optional | Period. | getPeriod(): ?\DateTime | setPeriod(?\DateTime period): void |
| `year` | `?int` | Optional | Fiscal year. | getYear(): ?int | setYear(?int year): void |
| `quarter` | `?int` | Optional | Fiscal quarter. | getQuarter(): ?int | setQuarter(?int quarter): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\FcfEstimatesInfoBuilder;
use FinnhubApiLib\Utils\DateTimeHelper;
use FinnhubApiLib\ApiHelper;

$fcfEstimatesInfo = FcfEstimatesInfoBuilder::init()
    ->fcfAvg(195.38)
    ->fcfHigh(99.36)
    ->fcfLow(135.88)
    ->numberAnalysts(222)
    ->period(DateTimeHelper::fromSimpleDate('2016-03-13'))
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

