
# Earning Result

*This model accepts additional fields of type array.*

## Structure

`EarningResult`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `actual` | `?float` | Optional | Actual earning result. | getActual(): ?float | setActual(?float actual): void |
| `estimate` | `?float` | Optional | Estimated earning. | getEstimate(): ?float | setEstimate(?float estimate): void |
| `surprise` | `?float` | Optional | Surprise - The difference between actual and estimate. | getSurprise(): ?float | setSurprise(?float surprise): void |
| `surprisePercent` | `?float` | Optional | Surprise percent. | getSurprisePercent(): ?float | setSurprisePercent(?float surprisePercent): void |
| `period` | `?DateTime` | Optional | Reported period. | getPeriod(): ?\DateTime | setPeriod(?\DateTime period): void |
| `symbol` | `?string` | Optional | Company symbol. | getSymbol(): ?string | setSymbol(?string symbol): void |
| `year` | `?int` | Optional | Fiscal year. | getYear(): ?int | setYear(?int year): void |
| `quarter` | `?int` | Optional | Fiscal quarter. | getQuarter(): ?int | setQuarter(?int quarter): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\EarningResultBuilder;
use FinnhubApiLib\Utils\DateTimeHelper;
use FinnhubApiLib\ApiHelper;

$earningResult = EarningResultBuilder::init()
    ->actual(124.72)
    ->estimate(64.62)
    ->surprise(208.62)
    ->surprisePercent(222.66)
    ->period(DateTimeHelper::fromSimpleDate('2016-03-13'))
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

