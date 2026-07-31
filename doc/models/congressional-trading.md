
# Congressional Trading

*This model accepts additional fields of type array.*

## Structure

`CongressionalTrading`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `symbol` | `?string` | Optional | Symbol of the company. | getSymbol(): ?string | setSymbol(?string symbol): void |
| `data` | [`?(CongressionalTransaction[])`](../../doc/models/congressional-transaction.md) | Optional | Array of stock trades. | getData(): ?array | setData(?array data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\CongressionalTradingBuilder;
use FinnhubApiLib\Models\Builders\CongressionalTransactionBuilder;
use FinnhubApiLib\ApiHelper;

$congressionalTrading = CongressionalTradingBuilder::init()
    ->symbol('symbol4')
    ->data(
        [
            CongressionalTransactionBuilder::init()
                ->amountFrom(30.74)
                ->amountTo(77.64)
                ->assetName('assetName0')
                ->filingDate('filingDate6')
                ->name('name0')
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            CongressionalTransactionBuilder::init()
                ->amountFrom(30.74)
                ->amountTo(77.64)
                ->assetName('assetName0')
                ->filingDate('filingDate6')
                ->name('name0')
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

