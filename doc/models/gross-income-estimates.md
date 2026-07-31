
# Gross Income Estimates

*This model accepts additional fields of type array.*

## Structure

`GrossIncomeEstimates`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `data` | [`?(GrossIncomeEstimatesInfo[])`](../../doc/models/gross-income-estimates-info.md) | Optional | List of estimates | getData(): ?array | setData(?array data): void |
| `freq` | `?string` | Optional | Frequency: annual or quarterly. | getFreq(): ?string | setFreq(?string freq): void |
| `symbol` | `?string` | Optional | Company symbol. | getSymbol(): ?string | setSymbol(?string symbol): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\GrossIncomeEstimatesBuilder;
use FinnhubApiLib\Models\Builders\GrossIncomeEstimatesInfoBuilder;
use FinnhubApiLib\Utils\DateTimeHelper;
use FinnhubApiLib\ApiHelper;

$grossIncomeEstimates = GrossIncomeEstimatesBuilder::init()
    ->data(
        [
            GrossIncomeEstimatesInfoBuilder::init()
                ->grossIncomeAvg(6.3)
                ->grossIncomeHigh(24.86)
                ->grossIncomeLow(139.54)
                ->numberAnalysts(22)
                ->period(DateTimeHelper::fromSimpleDate('2016-03-13'))
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            GrossIncomeEstimatesInfoBuilder::init()
                ->grossIncomeAvg(6.3)
                ->grossIncomeHigh(24.86)
                ->grossIncomeLow(139.54)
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

