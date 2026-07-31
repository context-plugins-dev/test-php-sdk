
# Transactions

*This model accepts additional fields of type array.*

## Structure

`Transactions`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `symbol` | `?string` | Optional | Symbol. | getSymbol(): ?string | setSymbol(?string symbol): void |
| `name` | `?string` | Optional | Insider's name. | getName(): ?string | setName(?string name): void |
| `share` | `?int` | Optional | Number of shares held after the transaction. | getShare(): ?int | setShare(?int share): void |
| `change` | `?int` | Optional | Number of share changed from the last period. A positive value suggests a <code>BUY</code> transaction. A negative value suggests a <code>SELL</code> transaction. | getChange(): ?int | setChange(?int change): void |
| `filingDate` | `?DateTime` | Optional | Filing date. | getFilingDate(): ?\DateTime | setFilingDate(?\DateTime filingDate): void |
| `transactionDate` | `?DateTime` | Optional | Transaction date. | getTransactionDate(): ?\DateTime | setTransactionDate(?\DateTime transactionDate): void |
| `transactionPrice` | `?float` | Optional | Average transaction price. | getTransactionPrice(): ?float | setTransactionPrice(?float transactionPrice): void |
| `transactionCode` | `?string` | Optional | Transaction code. A list of codes and their meanings can be found <a href="https://www.sec.gov/about/forms/form4data.pdf" target="_blank" rel="noopener">here</a>. | getTransactionCode(): ?string | setTransactionCode(?string transactionCode): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\TransactionsBuilder;
use FinnhubApiLib\Utils\DateTimeHelper;
use FinnhubApiLib\ApiHelper;

$transactions = TransactionsBuilder::init()
    ->symbol('symbol0')
    ->name('name8')
    ->share(140)
    ->change(88)
    ->filingDate(DateTimeHelper::fromSimpleDate('2016-03-13'))
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

