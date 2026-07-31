
# Revenue Estimates

*This model accepts additional fields of type array.*

## Structure

`RevenueEstimates`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `data` | [`?(RevenueEstimatesInfo[])`](../../doc/models/revenue-estimates-info.md) | Optional | List of estimates | getData(): ?array | setData(?array data): void |
| `freq` | `?string` | Optional | Frequency: annual or quarterly. | getFreq(): ?string | setFreq(?string freq): void |
| `symbol` | `?string` | Optional | Company symbol. | getSymbol(): ?string | setSymbol(?string symbol): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\RevenueEstimatesBuilder;
use FinnhubApiLib\Models\Builders\RevenueEstimatesInfoBuilder;
use FinnhubApiLib\Utils\DateTimeHelper;
use FinnhubApiLib\ApiHelper;

$revenueEstimates = RevenueEstimatesBuilder::init()
    ->data(
        [
            RevenueEstimatesInfoBuilder::init()
                ->revenueAvg(146.46)
                ->revenueHigh(170.4)
                ->revenueLow(169.9)
                ->numberAnalysts(22)
                ->period(DateTimeHelper::fromSimpleDate('2016-03-13'))
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            RevenueEstimatesInfoBuilder::init()
                ->revenueAvg(146.46)
                ->revenueHigh(170.4)
                ->revenueLow(169.9)
                ->numberAnalysts(22)
                ->period(DateTimeHelper::fromSimpleDate('2016-03-13'))
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->freq('freq8')
    ->symbol('symbol8')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

