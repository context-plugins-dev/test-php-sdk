
# Company Earnings Quality Score Data

*This model accepts additional fields of type array.*

## Structure

`CompanyEarningsQualityScoreData`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `period` | `?string` | Optional | Period | getPeriod(): ?string | setPeriod(?string period): void |
| `growth` | `?float` | Optional | Growth Score | getGrowth(): ?float | setGrowth(?float growth): void |
| `profitability` | `?float` | Optional | Profitability Score | getProfitability(): ?float | setProfitability(?float profitability): void |
| `cashGenerationCapitalAllocation` | `?float` | Optional | Cash Generation and Capital Allocation | getCashGenerationCapitalAllocation(): ?float | setCashGenerationCapitalAllocation(?float cashGenerationCapitalAllocation): void |
| `leverage` | `?float` | Optional | Leverage Score | getLeverage(): ?float | setLeverage(?float leverage): void |
| `score` | `?float` | Optional | Total Score | getScore(): ?float | setScore(?float score): void |
| `letterScore` | `?string` | Optional | Letter Score | getLetterScore(): ?string | setLetterScore(?string letterScore): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\CompanyEarningsQualityScoreDataBuilder;
use FinnhubApiLib\ApiHelper;

$companyEarningsQualityScoreData = CompanyEarningsQualityScoreDataBuilder::init()
    ->period('period8')
    ->growth(6.28)
    ->profitability(34.34)
    ->cashGenerationCapitalAllocation(34.22)
    ->leverage(148.84)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

