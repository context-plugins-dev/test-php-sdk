
# Aggregate Indicators

*This model accepts additional fields of type array.*

## Structure

`AggregateIndicators`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `technicalAnalysis` | [`?TechnicalAnalysis`](../../doc/models/technical-analysis.md) | Optional | - | getTechnicalAnalysis(): ?TechnicalAnalysis | setTechnicalAnalysis(?TechnicalAnalysis technicalAnalysis): void |
| `trend` | [`?Trend`](../../doc/models/trend.md) | Optional | - | getTrend(): ?Trend | setTrend(?Trend trend): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\AggregateIndicatorsBuilder;
use FinnhubApiLib\Models\Builders\TechnicalAnalysisBuilder;
use FinnhubApiLib\Models\Builders\IndicatorBuilder;
use FinnhubApiLib\ApiHelper;
use FinnhubApiLib\Models\Builders\TrendBuilder;

$aggregateIndicators = AggregateIndicatorsBuilder::init()
    ->technicalAnalysis(
        TechnicalAnalysisBuilder::init()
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
            ->build()
    )
    ->trend(
        TrendBuilder::init()
            ->adx(120.96)
            ->trending(false)
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

