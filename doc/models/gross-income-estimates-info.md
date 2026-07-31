
# Gross Income Estimates Info

*This model accepts additional fields of type array.*

## Structure

`GrossIncomeEstimatesInfo`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `grossIncomeAvg` | `?float` | Optional | Average gross income estimates including Finnhub's proprietary estimates. | getGrossIncomeAvg(): ?float | setGrossIncomeAvg(?float grossIncomeAvg): void |
| `grossIncomeHigh` | `?float` | Optional | Highest estimate. | getGrossIncomeHigh(): ?float | setGrossIncomeHigh(?float grossIncomeHigh): void |
| `grossIncomeLow` | `?float` | Optional | Lowest estimate. | getGrossIncomeLow(): ?float | setGrossIncomeLow(?float grossIncomeLow): void |
| `numberAnalysts` | `?int` | Optional | Number of Analysts. | getNumberAnalysts(): ?int | setNumberAnalysts(?int numberAnalysts): void |
| `period` | `?DateTime` | Optional | Period. | getPeriod(): ?\DateTime | setPeriod(?\DateTime period): void |
| `year` | `?int` | Optional | Fiscal year. | getYear(): ?int | setYear(?int year): void |
| `quarter` | `?int` | Optional | Fiscal quarter. | getQuarter(): ?int | setQuarter(?int quarter): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\GrossIncomeEstimatesInfoBuilder;
use FinnhubApiLib\Utils\DateTimeHelper;
use FinnhubApiLib\ApiHelper;

$grossIncomeEstimatesInfo = GrossIncomeEstimatesInfoBuilder::init()
    ->grossIncomeAvg(240.52)
    ->grossIncomeHigh(3.08)
    ->grossIncomeLow(117.76)
    ->numberAnalysts(148)
    ->period(DateTimeHelper::fromSimpleDate('2016-03-13'))
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

