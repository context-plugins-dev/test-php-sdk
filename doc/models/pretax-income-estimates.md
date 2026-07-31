
# Pretax Income Estimates

*This model accepts additional fields of type array.*

## Structure

`PretaxIncomeEstimates`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `data` | [`?(PretaxIncomeEstimatesInfo[])`](../../doc/models/pretax-income-estimates-info.md) | Optional | List of estimates | getData(): ?array | setData(?array data): void |
| `freq` | `?string` | Optional | Frequency: annual or quarterly. | getFreq(): ?string | setFreq(?string freq): void |
| `symbol` | `?string` | Optional | Company symbol. | getSymbol(): ?string | setSymbol(?string symbol): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\PretaxIncomeEstimatesBuilder;
use FinnhubApiLib\Models\Builders\PretaxIncomeEstimatesInfoBuilder;
use FinnhubApiLib\Utils\DateTimeHelper;
use FinnhubApiLib\ApiHelper;

$pretaxIncomeEstimates = PretaxIncomeEstimatesBuilder::init()
    ->data(
        [
            PretaxIncomeEstimatesInfoBuilder::init()
                ->pretaxIncomeAvg(24.96)
                ->pretaxIncomeHigh(32.4)
                ->pretaxIncomeLow(219.9)
                ->numberAnalysts(22)
                ->period(DateTimeHelper::fromSimpleDate('2016-03-13'))
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            PretaxIncomeEstimatesInfoBuilder::init()
                ->pretaxIncomeAvg(24.96)
                ->pretaxIncomeHigh(32.4)
                ->pretaxIncomeLow(219.9)
                ->numberAnalysts(22)
                ->period(DateTimeHelper::fromSimpleDate('2016-03-13'))
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            PretaxIncomeEstimatesInfoBuilder::init()
                ->pretaxIncomeAvg(24.96)
                ->pretaxIncomeHigh(32.4)
                ->pretaxIncomeLow(219.9)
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

