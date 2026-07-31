
# Technical Analysis

*This model accepts additional fields of type array.*

## Structure

`TechnicalAnalysis`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `count` | [`?Indicator`](../../doc/models/indicator.md) | Optional | - | getCount(): ?Indicator | setCount(?Indicator count): void |
| `signal` | `?string` | Optional | Aggregate Signal | getSignal(): ?string | setSignal(?string signal): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\TechnicalAnalysisBuilder;
use FinnhubApiLib\Models\Builders\IndicatorBuilder;
use FinnhubApiLib\ApiHelper;

$technicalAnalysis = TechnicalAnalysisBuilder::init()
    ->count(
        IndicatorBuilder::init()
            ->buy(68)
            ->neutral(246)
            ->sell(66)
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    )
    ->signal('signal8')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

