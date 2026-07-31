
# Investment Themes

*This model accepts additional fields of type array.*

## Structure

`InvestmentThemes`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `theme` | `?string` | Optional | Investment theme | getTheme(): ?string | setTheme(?string theme): void |
| `data` | [`?(InvestmentThemePortfolio[])`](../../doc/models/investment-theme-portfolio.md) | Optional | Investment theme portfolio. | getData(): ?array | setData(?array data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\InvestmentThemesBuilder;
use FinnhubApiLib\Models\Builders\InvestmentThemePortfolioBuilder;
use FinnhubApiLib\ApiHelper;

$investmentThemes = InvestmentThemesBuilder::init()
    ->theme('theme0')
    ->data(
        [
            InvestmentThemePortfolioBuilder::init()
                ->symbol('symbol2')
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

