
# Crypto Candles

*This model accepts additional fields of type array.*

## Structure

`CryptoCandles`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `o` | `?(float[])` | Optional | List of open prices for returned candles. | getO(): ?array | setO(?array o): void |
| `h` | `?(float[])` | Optional | List of high prices for returned candles. | getH(): ?array | setH(?array h): void |
| `l` | `?(float[])` | Optional | List of low prices for returned candles. | getL(): ?array | setL(?array l): void |
| `c` | `?(float[])` | Optional | List of close prices for returned candles. | getC(): ?array | setC(?array c): void |
| `v` | `?(float[])` | Optional | List of volume data for returned candles. | getV(): ?array | setV(?array v): void |
| `t` | `?(int[])` | Optional | List of timestamp for returned candles. | getT(): ?array | setT(?array t): void |
| `s` | `?string` | Optional | Status of the response. This field can either be ok or no_data. | getS(): ?string | setS(?string s): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\CryptoCandlesBuilder;
use FinnhubApiLib\ApiHelper;

$cryptoCandles = CryptoCandlesBuilder::init()
    ->o(
        [
            228.03,
            228.04
        ]
    )
    ->h(
        [
            197.03,
            197.04,
            197.05
        ]
    )
    ->l(
        [
            41.11
        ]
    )
    ->c(
        [
            27.7
        ]
    )
    ->v(
        [
            236.5,
            236.51,
            236.52
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

