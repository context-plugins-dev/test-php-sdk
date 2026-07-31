
# Usa Spending Result

*This model accepts additional fields of type array.*

## Structure

`UsaSpendingResult`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `symbol` | `?string` | Optional | Symbol. | getSymbol(): ?string | setSymbol(?string symbol): void |
| `data` | [`?(UsaSpending[])`](../../doc/models/usa-spending.md) | Optional | Array of government's spending data points. | getData(): ?array | setData(?array data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\UsaSpendingResultBuilder;
use FinnhubApiLib\Models\Builders\UsaSpendingBuilder;
use FinnhubApiLib\ApiHelper;

$usaSpendingResult = UsaSpendingResultBuilder::init()
    ->symbol('symbol2')
    ->data(
        [
            UsaSpendingBuilder::init()
                ->symbol('symbol2')
                ->recipientName('recipientName4')
                ->recipientParentName('recipientParentName2')
                ->awardDescription('awardDescription8')
                ->country('country4')
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            UsaSpendingBuilder::init()
                ->symbol('symbol2')
                ->recipientName('recipientName4')
                ->recipientParentName('recipientParentName2')
                ->awardDescription('awardDescription8')
                ->country('country4')
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            UsaSpendingBuilder::init()
                ->symbol('symbol2')
                ->recipientName('recipientName4')
                ->recipientParentName('recipientParentName2')
                ->awardDescription('awardDescription8')
                ->country('country4')
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

