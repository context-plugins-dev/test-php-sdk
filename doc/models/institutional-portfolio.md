
# Institutional Portfolio

*This model accepts additional fields of type array.*

## Structure

`InstitutionalPortfolio`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `name` | `?string` | Optional | Investor's name. | getName(): ?string | setName(?string name): void |
| `cik` | `?string` | Optional | CIK. | getCik(): ?string | setCik(?string cik): void |
| `data` | [`?(InstitutionalPortfolioGroup[])`](../../doc/models/institutional-portfolio-group.md) | Optional | Array of positions. | getData(): ?array | setData(?array data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\InstitutionalPortfolioBuilder;
use FinnhubApiLib\Models\Builders\InstitutionalPortfolioGroupBuilder;
use FinnhubApiLib\Models\Builders\InstitutionalPortfolioInfoBuilder;
use FinnhubApiLib\ApiHelper;

$institutionalPortfolio = InstitutionalPortfolioBuilder::init()
    ->name('name8')
    ->cik('cik0')
    ->data(
        [
            InstitutionalPortfolioGroupBuilder::init()
                ->reportDate('reportDate8')
                ->filingDate('filingDate6')
                ->portfolio(
                    [
                        InstitutionalPortfolioInfoBuilder::init()
                            ->symbol('symbol6')
                            ->cusip('cusip2')
                            ->name('name4')
                            ->putCall('putCall4')
                            ->change(108.58)
                            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                            ->build(),
                        InstitutionalPortfolioInfoBuilder::init()
                            ->symbol('symbol6')
                            ->cusip('cusip2')
                            ->name('name4')
                            ->putCall('putCall4')
                            ->change(108.58)
                            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                            ->build(),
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
                ->build(),
            InstitutionalPortfolioGroupBuilder::init()
                ->reportDate('reportDate8')
                ->filingDate('filingDate6')
                ->portfolio(
                    [
                        InstitutionalPortfolioInfoBuilder::init()
                            ->symbol('symbol6')
                            ->cusip('cusip2')
                            ->name('name4')
                            ->putCall('putCall4')
                            ->change(108.58)
                            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                            ->build(),
                        InstitutionalPortfolioInfoBuilder::init()
                            ->symbol('symbol6')
                            ->cusip('cusip2')
                            ->name('name4')
                            ->putCall('putCall4')
                            ->change(108.58)
                            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                            ->build(),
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
                ->build(),
            InstitutionalPortfolioGroupBuilder::init()
                ->reportDate('reportDate8')
                ->filingDate('filingDate6')
                ->portfolio(
                    [
                        InstitutionalPortfolioInfoBuilder::init()
                            ->symbol('symbol6')
                            ->cusip('cusip2')
                            ->name('name4')
                            ->putCall('putCall4')
                            ->change(108.58)
                            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                            ->build(),
                        InstitutionalPortfolioInfoBuilder::init()
                            ->symbol('symbol6')
                            ->cusip('cusip2')
                            ->name('name4')
                            ->putCall('putCall4')
                            ->change(108.58)
                            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                            ->build(),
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
                ->build()
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

