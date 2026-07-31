
# Institutional Portfolio Group

*This model accepts additional fields of type array.*

## Structure

`InstitutionalPortfolioGroup`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `reportDate` | `?string` | Optional | Report date. | getReportDate(): ?string | setReportDate(?string reportDate): void |
| `filingDate` | `?string` | Optional | Filing date. | getFilingDate(): ?string | setFilingDate(?string filingDate): void |
| `portfolio` | [`?(InstitutionalPortfolioInfo[])`](../../doc/models/institutional-portfolio-info.md) | Optional | Array of positions. | getPortfolio(): ?array | setPortfolio(?array portfolio): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\InstitutionalPortfolioGroupBuilder;
use FinnhubApiLib\Models\Builders\InstitutionalPortfolioInfoBuilder;
use FinnhubApiLib\ApiHelper;

$institutionalPortfolioGroup = InstitutionalPortfolioGroupBuilder::init()
    ->reportDate('reportDate0')
    ->filingDate('filingDate8')
    ->portfolio(
        [
            InstitutionalPortfolioInfoBuilder::init()
                ->symbol('symbol6')
                ->cusip('cusip2')
                ->name('name4')
                ->putCall('putCall4')
                ->change(108.58)
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

