
# Insider Sentiments

*This model accepts additional fields of type array.*

## Structure

`InsiderSentiments`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `symbol` | `?string` | Optional | Symbol of the company. | getSymbol(): ?string | setSymbol(?string symbol): void |
| `data` | [`?(InsiderSentimentsData[])`](../../doc/models/insider-sentiments-data.md) | Optional | Array of sentiment data. | getData(): ?array | setData(?array data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\InsiderSentimentsBuilder;
use FinnhubApiLib\Models\Builders\InsiderSentimentsDataBuilder;
use FinnhubApiLib\ApiHelper;

$insiderSentiments = InsiderSentimentsBuilder::init()
    ->symbol('symbol2')
    ->data(
        [
            InsiderSentimentsDataBuilder::init()
                ->symbol('symbol2')
                ->year(34)
                ->month(2)
                ->change(240)
                ->mspr(220.16)
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            InsiderSentimentsDataBuilder::init()
                ->symbol('symbol2')
                ->year(34)
                ->month(2)
                ->change(240)
                ->mspr(220.16)
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

