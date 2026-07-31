
# Investment Theme Portfolio

*This model accepts additional fields of type array.*

## Structure

`InvestmentThemePortfolio`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `symbol` | `?string` | Optional | Symbol | getSymbol(): ?string | setSymbol(?string symbol): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\InvestmentThemePortfolioBuilder;
use FinnhubApiLib\ApiHelper;

$investmentThemePortfolio = InvestmentThemePortfolioBuilder::init()
    ->symbol('symbol8')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

