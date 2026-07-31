
# Ocf Estimates

*This model accepts additional fields of type array.*

## Structure

`OcfEstimates`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `data` | [`?(OcfEstimatesInfo[])`](../../doc/models/ocf-estimates-info.md) | Optional | List of estimates | getData(): ?array | setData(?array data): void |
| `freq` | `?string` | Optional | Frequency: annual or quarterly. | getFreq(): ?string | setFreq(?string freq): void |
| `symbol` | `?string` | Optional | Company symbol. | getSymbol(): ?string | setSymbol(?string symbol): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\OcfEstimatesBuilder;
use FinnhubApiLib\Models\Builders\OcfEstimatesInfoBuilder;
use FinnhubApiLib\Utils\DateTimeHelper;
use FinnhubApiLib\ApiHelper;

$ocfEstimates = OcfEstimatesBuilder::init()
    ->data(
        [
            OcfEstimatesInfoBuilder::init()
                ->ocfAvg(154.7)
                ->ocfHigh(86.66)
                ->ocfLow(85.28)
                ->numberAnalysts(22)
                ->period(DateTimeHelper::fromSimpleDate('2016-03-13'))
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->freq('freq0')
    ->symbol('symbol4')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

