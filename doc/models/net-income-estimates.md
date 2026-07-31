
# Net Income Estimates

*This model accepts additional fields of type array.*

## Structure

`NetIncomeEstimates`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `data` | [`?(NetIncomeEstimatesInfo[])`](../../doc/models/net-income-estimates-info.md) | Optional | List of estimates | getData(): ?array | setData(?array data): void |
| `freq` | `?string` | Optional | Frequency: annual or quarterly. | getFreq(): ?string | setFreq(?string freq): void |
| `symbol` | `?string` | Optional | Company symbol. | getSymbol(): ?string | setSymbol(?string symbol): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\NetIncomeEstimatesBuilder;
use FinnhubApiLib\Models\Builders\NetIncomeEstimatesInfoBuilder;
use FinnhubApiLib\Utils\DateTimeHelper;
use FinnhubApiLib\ApiHelper;

$netIncomeEstimates = NetIncomeEstimatesBuilder::init()
    ->data(
        [
            NetIncomeEstimatesInfoBuilder::init()
                ->netIncomeAvg(82.54)
                ->netIncomeHigh(137.54)
                ->netIncomeLow(197.46)
                ->numberAnalysts(22)
                ->period(DateTimeHelper::fromSimpleDate('2016-03-13'))
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            NetIncomeEstimatesInfoBuilder::init()
                ->netIncomeAvg(82.54)
                ->netIncomeHigh(137.54)
                ->netIncomeLow(197.46)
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

