
# Dps Estimates

*This model accepts additional fields of type array.*

## Structure

`DpsEstimates`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `data` | [`?(DpsEstimatesInfo[])`](../../doc/models/dps-estimates-info.md) | Optional | List of estimates | getData(): ?array | setData(?array data): void |
| `freq` | `?string` | Optional | Frequency: annual or quarterly. | getFreq(): ?string | setFreq(?string freq): void |
| `symbol` | `?string` | Optional | Company symbol. | getSymbol(): ?string | setSymbol(?string symbol): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\DpsEstimatesBuilder;
use FinnhubApiLib\Models\Builders\DpsEstimatesInfoBuilder;
use FinnhubApiLib\Utils\DateTimeHelper;
use FinnhubApiLib\ApiHelper;

$dpsEstimates = DpsEstimatesBuilder::init()
    ->data(
        [
            DpsEstimatesInfoBuilder::init()
                ->dpsAvg(62.58)
                ->dpsHigh(37.28)
                ->dpsLow(228.44)
                ->numberAnalysts(22)
                ->period(DateTimeHelper::fromSimpleDate('2016-03-13'))
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            DpsEstimatesInfoBuilder::init()
                ->dpsAvg(62.58)
                ->dpsHigh(37.28)
                ->dpsLow(228.44)
                ->numberAnalysts(22)
                ->period(DateTimeHelper::fromSimpleDate('2016-03-13'))
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->freq('freq4')
    ->symbol('symbol8')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

