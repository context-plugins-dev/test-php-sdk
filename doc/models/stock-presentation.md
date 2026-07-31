
# Stock Presentation

*This model accepts additional fields of type array.*

## Structure

`StockPresentation`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `symbol` | `?string` | Optional | Company symbol. | getSymbol(): ?string | setSymbol(?string symbol): void |
| `res` | [`?(PresentationData[])`](../../doc/models/presentation-data.md) | Optional | Presentation data. | getRes(): ?array | setRes(?array res): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\StockPresentationBuilder;
use FinnhubApiLib\Models\Builders\PresentationDataBuilder;
use FinnhubApiLib\ApiHelper;

$stockPresentation = StockPresentationBuilder::init()
    ->symbol('symbol4')
    ->res(
        [
            PresentationDataBuilder::init()
                ->quarter(114)
                ->year(194)
                ->url('url8')
                ->title('title0')
                ->atTime('atTime4')
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

