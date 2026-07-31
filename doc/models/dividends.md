
# Dividends

*This model accepts additional fields of type array.*

## Structure

`Dividends`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `symbol` | `?string` | Optional | Symbol. | getSymbol(): ?string | setSymbol(?string symbol): void |
| `date` | `?DateTime` | Optional | Ex-Dividend date. | getDate(): ?\DateTime | setDate(?\DateTime date): void |
| `amount` | `?float` | Optional | Amount in local currency. | getAmount(): ?float | setAmount(?float amount): void |
| `adjustedAmount` | `?float` | Optional | Adjusted dividend. | getAdjustedAmount(): ?float | setAdjustedAmount(?float adjustedAmount): void |
| `payDate` | `?DateTime` | Optional | Pay date. | getPayDate(): ?\DateTime | setPayDate(?\DateTime payDate): void |
| `recordDate` | `?DateTime` | Optional | Record date. | getRecordDate(): ?\DateTime | setRecordDate(?\DateTime recordDate): void |
| `declarationDate` | `?DateTime` | Optional | Declaration date. | getDeclarationDate(): ?\DateTime | setDeclarationDate(?\DateTime declarationDate): void |
| `currency` | `?string` | Optional | Currency. | getCurrency(): ?string | setCurrency(?string currency): void |
| `freq` | `?string` | Optional | <p>Dividend frequency. Can be 1 of the following values:</p><ul><br><li><code>0: Annually</code></li><br><li><code>1: Monthly</code></li><br><li><code>2: Quarterly</code></li><br><li><code>3: Semi-annually</code></li><br><li><code>4: Other/Unknown</code></li><br><li><code>5: Bimonthly</code></li><br><li><code>6: Trimesterly</code></li><br><li><code>7: Weekly</code></li><br></ul><br> | getFreq(): ?string | setFreq(?string freq): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\DividendsBuilder;
use FinnhubApiLib\Utils\DateTimeHelper;
use FinnhubApiLib\ApiHelper;

$dividends = DividendsBuilder::init()
    ->symbol('symbol0')
    ->date(DateTimeHelper::fromSimpleDate('2016-03-13'))
    ->amount(140.6)
    ->adjustedAmount(244.06)
    ->payDate(DateTimeHelper::fromSimpleDate('2016-03-13'))
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

