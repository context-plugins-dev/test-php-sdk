
# Ebit Estimates Info

*This model accepts additional fields of type array.*

## Structure

`EbitEstimatesInfo`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `ebitAvg` | `?float` | Optional | Average EBIT estimates including Finnhub's proprietary estimates. | getEbitAvg(): ?float | setEbitAvg(?float ebitAvg): void |
| `ebitHigh` | `?float` | Optional | Highest estimate. | getEbitHigh(): ?float | setEbitHigh(?float ebitHigh): void |
| `ebitLow` | `?float` | Optional | Lowest estimate. | getEbitLow(): ?float | setEbitLow(?float ebitLow): void |
| `numberAnalysts` | `?int` | Optional | Number of Analysts. | getNumberAnalysts(): ?int | setNumberAnalysts(?int numberAnalysts): void |
| `period` | `?DateTime` | Optional | Period. | getPeriod(): ?\DateTime | setPeriod(?\DateTime period): void |
| `year` | `?int` | Optional | Fiscal year. | getYear(): ?int | setYear(?int year): void |
| `quarter` | `?int` | Optional | Fiscal quarter. | getQuarter(): ?int | setQuarter(?int quarter): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\EbitEstimatesInfoBuilder;
use FinnhubApiLib\Utils\DateTimeHelper;
use FinnhubApiLib\ApiHelper;

$ebitEstimatesInfo = EbitEstimatesInfoBuilder::init()
    ->ebitAvg(161.64)
    ->ebitHigh(193.26)
    ->ebitLow(75.36)
    ->numberAnalysts(228)
    ->period(DateTimeHelper::fromSimpleDate('2016-03-13'))
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

