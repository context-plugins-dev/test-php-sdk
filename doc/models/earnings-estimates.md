
# Earnings Estimates

*This model accepts additional fields of type array.*

## Structure

`EarningsEstimates`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `data` | [`?(EarningsEstimatesInfo[])`](../../doc/models/earnings-estimates-info.md) | Optional | List of estimates | getData(): ?array | setData(?array data): void |
| `freq` | `?string` | Optional | Frequency: annual or quarterly. | getFreq(): ?string | setFreq(?string freq): void |
| `symbol` | `?string` | Optional | Company symbol. | getSymbol(): ?string | setSymbol(?string symbol): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\EarningsEstimatesBuilder;
use FinnhubApiLib\Models\Builders\EarningsEstimatesInfoBuilder;
use FinnhubApiLib\Utils\DateTimeHelper;
use FinnhubApiLib\ApiHelper;

$earningsEstimates = EarningsEstimatesBuilder::init()
    ->data(
        [
            EarningsEstimatesInfoBuilder::init()
                ->epsAvg(224)
                ->epsHigh(210.4)
                ->epsLow(200.48)
                ->numberAnalysts(22)
                ->period(DateTimeHelper::fromSimpleDate('2016-03-13'))
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            EarningsEstimatesInfoBuilder::init()
                ->epsAvg(224)
                ->epsHigh(210.4)
                ->epsLow(200.48)
                ->numberAnalysts(22)
                ->period(DateTimeHelper::fromSimpleDate('2016-03-13'))
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            EarningsEstimatesInfoBuilder::init()
                ->epsAvg(224)
                ->epsHigh(210.4)
                ->epsLow(200.48)
                ->numberAnalysts(22)
                ->period(DateTimeHelper::fromSimpleDate('2016-03-13'))
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->freq('freq6')
    ->symbol('symbol0')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

