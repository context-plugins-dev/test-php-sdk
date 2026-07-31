
# Bond Candles

*This model accepts additional fields of type array.*

## Structure

`BondCandles`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `c` | `?(float[])` | Optional | List of close prices for returned candles. | getC(): ?array | setC(?array c): void |
| `t` | `?(int[])` | Optional | List of timestamp for returned candles. | getT(): ?array | setT(?array t): void |
| `s` | `?string` | Optional | Status of the response. This field can either be ok or no_data. | getS(): ?string | setS(?string s): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\BondCandlesBuilder;
use FinnhubApiLib\ApiHelper;

$bondCandles = BondCandlesBuilder::init()
    ->c(
        [
            181.74,
            181.73,
            181.72
        ]
    )
    ->t(
        [
            93,
            94,
            95
        ]
    )
    ->s('s0')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

