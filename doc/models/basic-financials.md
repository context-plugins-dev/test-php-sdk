
# Basic Financials

*This model accepts additional fields of type array.*

## Structure

`BasicFinancials`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `symbol` | `?string` | Optional | Symbol of the company. | getSymbol(): ?string | setSymbol(?string symbol): void |
| `metricType` | `?string` | Optional | Metric type. | getMetricType(): ?string | setMetricType(?string metricType): void |
| `series` | `?array` | Optional | - | getSeries(): ?array | setSeries(?array series): void |
| `metric` | `?array` | Optional | - | getMetric(): ?array | setMetric(?array metric): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\BasicFinancialsBuilder;
use FinnhubApiLib\ApiHelper;

$basicFinancials = BasicFinancialsBuilder::init()
    ->symbol('symbol0')
    ->metricType('metricType4')
    ->series(ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->metric(ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

