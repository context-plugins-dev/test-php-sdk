
# Support Resistance

*This model accepts additional fields of type array.*

## Structure

`SupportResistance`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `levels` | `?(float[])` | Optional | Array of support and resistance levels. | getLevels(): ?array | setLevels(?array levels): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\SupportResistanceBuilder;
use FinnhubApiLib\ApiHelper;

$supportResistance = SupportResistanceBuilder::init()
    ->levels(
        [
            94.37,
            94.38,
            94.39
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

