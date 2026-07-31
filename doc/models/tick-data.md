
# Tick Data

*This model accepts additional fields of type array.*

## Structure

`TickData`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `s` | `?string` | Optional | Symbol. | getS(): ?string | setS(?string s): void |
| `skip` | `?int` | Optional | Number of ticks skipped. | getSkip(): ?int | setSkip(?int skip): void |
| `count` | `?int` | Optional | Number of ticks returned. If <code>count</code> < <code>limit</code>, all data for that date has been returned. | getCount(): ?int | setCount(?int count): void |
| `total` | `?int` | Optional | Total number of ticks for that date. | getTotal(): ?int | setTotal(?int total): void |
| `v` | `?(float[])` | Optional | List of volume data. | getV(): ?array | setV(?array v): void |
| `p` | `?(float[])` | Optional | List of price data. | getP(): ?array | setP(?array p): void |
| `t` | `?(int[])` | Optional | List of timestamp in UNIX ms. | getT(): ?array | setT(?array t): void |
| `x` | `?(string[])` | Optional | List of venues/exchanges. A list of exchange codes can be found <a target="_blank" href="https://docs.google.com/spreadsheets/d/1Tj53M1svmr-hfEtbk6_NpVR1yAyGLMaH6ByYU6CG0ZY/edit?usp=sharing",>here</a> | getX(): ?array | setX(?array x): void |
| `c` | `?(string[][])` | Optional | List of trade conditions. A comprehensive list of trade conditions code can be found <a target="_blank" href="https://docs.google.com/spreadsheets/d/1PUxiSWPHSODbaTaoL2Vef6DgU-yFtlRGZf19oBb9Hp0/edit?usp=sharing">here</a> | getC(): ?array | setC(?array c): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\TickDataBuilder;
use FinnhubApiLib\ApiHelper;

$tickData = TickDataBuilder::init()
    ->s('s8')
    ->skip(240)
    ->count(60)
    ->total(10)
    ->v(
        [
            214.66
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

