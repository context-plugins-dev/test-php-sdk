
# Recommendation Trend

*This model accepts additional fields of type array.*

## Structure

`RecommendationTrend`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `symbol` | `?string` | Optional | Company symbol. | getSymbol(): ?string | setSymbol(?string symbol): void |
| `buy` | `?int` | Optional | Number of recommendations that fall into the Buy category | getBuy(): ?int | setBuy(?int buy): void |
| `hold` | `?int` | Optional | Number of recommendations that fall into the Hold category | getHold(): ?int | setHold(?int hold): void |
| `period` | `?string` | Optional | Updated period | getPeriod(): ?string | setPeriod(?string period): void |
| `sell` | `?int` | Optional | Number of recommendations that fall into the Sell category | getSell(): ?int | setSell(?int sell): void |
| `strongBuy` | `?int` | Optional | Number of recommendations that fall into the Strong Buy category | getStrongBuy(): ?int | setStrongBuy(?int strongBuy): void |
| `strongSell` | `?int` | Optional | Number of recommendations that fall into the Strong Sell category | getStrongSell(): ?int | setStrongSell(?int strongSell): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\RecommendationTrendBuilder;
use FinnhubApiLib\ApiHelper;

$recommendationTrend = RecommendationTrendBuilder::init()
    ->symbol('symbol4')
    ->buy(14)
    ->hold(100)
    ->period('period4')
    ->sell(12)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

