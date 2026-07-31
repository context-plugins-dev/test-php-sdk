
# Sector Metric Data

*This model accepts additional fields of type array.*

## Structure

`SectorMetricData`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `sector` | `?string` | Optional | Sector | getSector(): ?string | setSector(?string sector): void |
| `metrics` | `?array` | Optional | Metrics data in key-value format. <code>a</code> and <code>m</code> fields are for average and median respectively. | getMetrics(): ?array | setMetrics(?array metrics): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\SectorMetricDataBuilder;
use FinnhubApiLib\ApiHelper;

$sectorMetricData = SectorMetricDataBuilder::init()
    ->sector('sector6')
    ->metrics(ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

