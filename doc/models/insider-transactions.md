
# Insider Transactions

*This model accepts additional fields of type array.*

## Structure

`InsiderTransactions`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `symbol` | `?string` | Optional | Symbol of the company. | getSymbol(): ?string | setSymbol(?string symbol): void |
| `data` | [`?(Transactions[])`](../../doc/models/transactions.md) | Optional | Array of insider transactions. | getData(): ?array | setData(?array data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\InsiderTransactionsBuilder;
use FinnhubApiLib\Models\Builders\TransactionsBuilder;
use FinnhubApiLib\Utils\DateTimeHelper;
use FinnhubApiLib\ApiHelper;

$insiderTransactions = InsiderTransactionsBuilder::init()
    ->symbol('symbol0')
    ->data(
        [
            TransactionsBuilder::init()
                ->symbol('symbol2')
                ->name('name0')
                ->share(36)
                ->change(240)
                ->filingDate(DateTimeHelper::fromSimpleDate('2016-03-13'))
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

