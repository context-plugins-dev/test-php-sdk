
# Pretax Income Estimates Info

*This model accepts additional fields of type array.*

## Structure

`PretaxIncomeEstimatesInfo`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `pretaxIncomeAvg` | `?float` | Optional | Average pretax income estimates including Finnhub's proprietary estimates. | getPretaxIncomeAvg(): ?float | setPretaxIncomeAvg(?float pretaxIncomeAvg): void |
| `pretaxIncomeHigh` | `?float` | Optional | Highest estimate. | getPretaxIncomeHigh(): ?float | setPretaxIncomeHigh(?float pretaxIncomeHigh): void |
| `pretaxIncomeLow` | `?float` | Optional | Lowest estimate. | getPretaxIncomeLow(): ?float | setPretaxIncomeLow(?float pretaxIncomeLow): void |
| `numberAnalysts` | `?int` | Optional | Number of Analysts. | getNumberAnalysts(): ?int | setNumberAnalysts(?int numberAnalysts): void |
| `period` | `?DateTime` | Optional | Period. | getPeriod(): ?\DateTime | setPeriod(?\DateTime period): void |
| `year` | `?int` | Optional | Fiscal year. | getYear(): ?int | setYear(?int year): void |
| `quarter` | `?int` | Optional | Fiscal quarter. | getQuarter(): ?int | setQuarter(?int quarter): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\PretaxIncomeEstimatesInfoBuilder;
use FinnhubApiLib\Utils\DateTimeHelper;
use FinnhubApiLib\ApiHelper;

$pretaxIncomeEstimatesInfo = PretaxIncomeEstimatesInfoBuilder::init()
    ->pretaxIncomeAvg(102.8)
    ->pretaxIncomeHigh(210.56)
    ->pretaxIncomeLow(142.06)
    ->numberAnalysts(174)
    ->period(DateTimeHelper::fromSimpleDate('2016-03-13'))
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

