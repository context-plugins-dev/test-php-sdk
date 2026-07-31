
# Breakdown Item

*This model accepts additional fields of type array.*

## Structure

`BreakdownItem`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `accessNumber` | `?string` | Optional | Access number of the report from which the data is sourced. | getAccessNumber(): ?string | setAccessNumber(?string accessNumber): void |
| `breakdown` | `?array` | Optional | - | getBreakdown(): ?array | setBreakdown(?array breakdown): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\BreakdownItemBuilder;
use FinnhubApiLib\ApiHelper;

$breakdownItem = BreakdownItemBuilder::init()
    ->accessNumber('accessNumber2')
    ->breakdown(ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

