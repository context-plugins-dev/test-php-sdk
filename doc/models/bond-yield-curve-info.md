
# Bond Yield Curve Info

*This model accepts additional fields of type array.*

## Structure

`BondYieldCurveInfo`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `d` | `?string` | Optional | Date of the reading | getD(): ?string | setD(?string d): void |
| `v` | `?float` | Optional | Value | getV(): ?float | setV(?float v): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\BondYieldCurveInfoBuilder;
use FinnhubApiLib\ApiHelper;

$bondYieldCurveInfo = BondYieldCurveInfoBuilder::init()
    ->d('d6')
    ->v(120.92)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

