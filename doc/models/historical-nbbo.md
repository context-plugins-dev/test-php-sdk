
# Historical Nbbo

*This model accepts additional fields of type array.*

## Structure

`HistoricalNbbo`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `s` | `?string` | Optional | Symbol. | getS(): ?string | setS(?string s): void |
| `skip` | `?int` | Optional | Number of ticks skipped. | getSkip(): ?int | setSkip(?int skip): void |
| `count` | `?int` | Optional | Number of ticks returned. If <code>count</code> < <code>limit</code>, all data for that date has been returned. | getCount(): ?int | setCount(?int count): void |
| `total` | `?int` | Optional | Total number of ticks for that date. | getTotal(): ?int | setTotal(?int total): void |
| `av` | `?(float[])` | Optional | List of Ask volume data. | getAv(): ?array | setAv(?array av): void |
| `a` | `?(float[])` | Optional | List of Ask price data. | getA(): ?array | setA(?array a): void |
| `ax` | `?(string[])` | Optional | List of venues/exchanges - Ask price. A list of exchange codes can be found <a target="_blank" href="https://docs.google.com/spreadsheets/d/1Tj53M1svmr-hfEtbk6_NpVR1yAyGLMaH6ByYU6CG0ZY/edit?usp=sharing",>here</a> | getAx(): ?array | setAx(?array ax): void |
| `bv` | `?(float[])` | Optional | List of Bid volume data. | getBv(): ?array | setBv(?array bv): void |
| `b` | `?(float[])` | Optional | List of Bid price data. | getB(): ?array | setB(?array b): void |
| `bx` | `?(string[])` | Optional | List of venues/exchanges - Bid price. A list of exchange codes can be found <a target="_blank" href="https://docs.google.com/spreadsheets/d/1Tj53M1svmr-hfEtbk6_NpVR1yAyGLMaH6ByYU6CG0ZY/edit?usp=sharing",>here</a> | getBx(): ?array | setBx(?array bx): void |
| `t` | `?(int[])` | Optional | List of timestamp in UNIX ms. | getT(): ?array | setT(?array t): void |
| `c` | `?(string[][])` | Optional | List of quote conditions. A comprehensive list of quote conditions code can be found <a target="_blank" href="https://docs.google.com/spreadsheets/d/1iiA6e7Osdtai0oPMOUzgAIKXCsay89dFDmsegz6OpEg/edit?usp=sharing">here</a> | getC(): ?array | setC(?array c): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\HistoricalNbboBuilder;
use FinnhubApiLib\ApiHelper;

$historicalNbbo = HistoricalNbboBuilder::init()
    ->s('s0')
    ->skip(194)
    ->count(14)
    ->total(220)
    ->av(
        [
            51.6,
            51.61
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

