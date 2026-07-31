
# Dividends 2

*This model accepts additional fields of type array.*

## Structure

`Dividends2`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `symbol` | `?string` | Optional | Symbol | getSymbol(): ?string | setSymbol(?string symbol): void |
| `data` | [`?(Dividends2Info[])`](../../doc/models/dividends-2-info.md) | Optional | - | getData(): ?array | setData(?array data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\Dividends2Builder;
use FinnhubApiLib\Models\Builders\Dividends2InfoBuilder;
use FinnhubApiLib\Utils\DateTimeHelper;
use FinnhubApiLib\ApiHelper;

$dividends2 = Dividends2Builder::init()
    ->symbol('symbol2')
    ->data(
        [
            Dividends2InfoBuilder::init()
                ->exDate(DateTimeHelper::fromSimpleDate('2016-03-13'))
                ->amount(43.32)
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            Dividends2InfoBuilder::init()
                ->exDate(DateTimeHelper::fromSimpleDate('2016-03-13'))
                ->amount(43.32)
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            Dividends2InfoBuilder::init()
                ->exDate(DateTimeHelper::fromSimpleDate('2016-03-13'))
                ->amount(43.32)
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

