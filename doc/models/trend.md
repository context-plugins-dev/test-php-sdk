
# Trend

*This model accepts additional fields of type array.*

## Structure

`Trend`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `adx` | `?float` | Optional | ADX reading | getAdx(): ?float | setAdx(?float adx): void |
| `trending` | `?bool` | Optional | Whether market is trending or going sideway | getTrending(): ?bool | setTrending(?bool trending): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\TrendBuilder;
use FinnhubApiLib\ApiHelper;

$trend = TrendBuilder::init()
    ->adx(120.96)
    ->trending(false)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

