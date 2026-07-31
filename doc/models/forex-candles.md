
# Forex Candles

*This model accepts additional fields of type array.*

## Structure

`ForexCandles`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `o` | `?(float[])` | Optional | List of open prices for returned candles. | getO(): ?array | setO(?array o): void |
| `h` | `?(float[])` | Optional | List of high prices for returned candles. | getH(): ?array | setH(?array h): void |
| `l` | `?(float[])` | Optional | List of low prices for returned candles. | getL(): ?array | setL(?array l): void |
| `c` | `?(float[])` | Optional | List of close prices for returned candles. | getC(): ?array | setC(?array c): void |
| `v` | `?(float[])` | Optional | List of volume data for returned candles. | getV(): ?array | setV(?array v): void |
| `t` | `?(float[])` | Optional | List of timestamp for returned candles. | getT(): ?array | setT(?array t): void |
| `s` | `?string` | Optional | Status of the response. This field can either be ok or no_data. | getS(): ?string | setS(?string s): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\ForexCandlesBuilder;
use FinnhubApiLib\ApiHelper;

$forexCandles = ForexCandlesBuilder::init()
    ->o(
        [
            228.07,
            228.08,
            228.09
        ]
    )
    ->h(
        [
            197.07
        ]
    )
    ->l(
        [
            41.15,
            41.16
        ]
    )
    ->c(
        [
            27.74,
            27.73,
            27.72
        ]
    )
    ->v(
        [
            236.54
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

