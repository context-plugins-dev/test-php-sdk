
# Sector Metric

*This model accepts additional fields of type array.*

## Structure

`SectorMetric`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `region` | `?string` | Optional | Region. | getRegion(): ?string | setRegion(?string region): void |
| `data` | [`?(SectorMetricData[])`](../../doc/models/sector-metric-data.md) | Optional | Metrics for each sector. | getData(): ?array | setData(?array data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\SectorMetricBuilder;
use FinnhubApiLib\Models\Builders\SectorMetricDataBuilder;
use FinnhubApiLib\ApiHelper;

$sectorMetric = SectorMetricBuilder::init()
    ->region('region4')
    ->data(
        [
            SectorMetricDataBuilder::init()
                ->sector('sector2')
                ->metrics(ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

