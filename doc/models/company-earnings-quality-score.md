
# Company Earnings Quality Score

*This model accepts additional fields of type array.*

## Structure

`CompanyEarningsQualityScore`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `symbol` | `?string` | Optional | Symbol | getSymbol(): ?string | setSymbol(?string symbol): void |
| `freq` | `?string` | Optional | Frequency | getFreq(): ?string | setFreq(?string freq): void |
| `data` | [`?(CompanyEarningsQualityScoreData[])`](../../doc/models/company-earnings-quality-score-data.md) | Optional | Array of earnings quality score. | getData(): ?array | setData(?array data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\CompanyEarningsQualityScoreBuilder;
use FinnhubApiLib\Models\Builders\CompanyEarningsQualityScoreDataBuilder;
use FinnhubApiLib\ApiHelper;

$companyEarningsQualityScore = CompanyEarningsQualityScoreBuilder::init()
    ->symbol('symbol2')
    ->freq('freq4')
    ->data(
        [
            CompanyEarningsQualityScoreDataBuilder::init()
                ->period('period2')
                ->growth(45.68)
                ->profitability(5.06)
                ->cashGenerationCapitalAllocation(73.62)
                ->leverage(188.24)
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

