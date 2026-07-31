
# Net Income Estimates Info

*This model accepts additional fields of type array.*

## Structure

`NetIncomeEstimatesInfo`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `netIncomeAvg` | `?float` | Optional | Average net income estimates including Finnhub's proprietary estimates. | getNetIncomeAvg(): ?float | setNetIncomeAvg(?float netIncomeAvg): void |
| `netIncomeHigh` | `?float` | Optional | Highest estimate. | getNetIncomeHigh(): ?float | setNetIncomeHigh(?float netIncomeHigh): void |
| `netIncomeLow` | `?float` | Optional | Lowest estimate. | getNetIncomeLow(): ?float | setNetIncomeLow(?float netIncomeLow): void |
| `numberAnalysts` | `?int` | Optional | Number of Analysts. | getNumberAnalysts(): ?int | setNumberAnalysts(?int numberAnalysts): void |
| `period` | `?DateTime` | Optional | Period. | getPeriod(): ?\DateTime | setPeriod(?\DateTime period): void |
| `year` | `?int` | Optional | Fiscal year. | getYear(): ?int | setYear(?int year): void |
| `quarter` | `?int` | Optional | Fiscal quarter. | getQuarter(): ?int | setQuarter(?int quarter): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\NetIncomeEstimatesInfoBuilder;
use FinnhubApiLib\Utils\DateTimeHelper;
use FinnhubApiLib\ApiHelper;

$netIncomeEstimatesInfo = NetIncomeEstimatesInfoBuilder::init()
    ->netIncomeAvg(187.22)
    ->netIncomeHigh(242.22)
    ->netIncomeLow(46.14)
    ->numberAnalysts(250)
    ->period(DateTimeHelper::fromSimpleDate('2016-03-13'))
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

