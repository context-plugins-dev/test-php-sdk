
# Economic Data Info

*This model accepts additional fields of type array.*

## Structure

`EconomicDataInfo`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `date` | `?string` | Optional | Date of the reading | getDate(): ?string | setDate(?string date): void |
| `value` | `?float` | Optional | Value | getValue(): ?float | setValue(?float value): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\EconomicDataInfoBuilder;
use FinnhubApiLib\ApiHelper;

$economicDataInfo = EconomicDataInfoBuilder::init()
    ->date('date6')
    ->value(6.1)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

