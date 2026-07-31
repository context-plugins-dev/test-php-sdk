
# Bond Tick Data

*This model accepts additional fields of type array.*

## Structure

`BondTickData`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `skip` | `?int` | Optional | Number of ticks skipped. | getSkip(): ?int | setSkip(?int skip): void |
| `count` | `?int` | Optional | Number of ticks returned. If <code>count</code> < <code>limit</code>, all data for that date has been returned. | getCount(): ?int | setCount(?int count): void |
| `total` | `?int` | Optional | Total number of ticks for that date. | getTotal(): ?int | setTotal(?int total): void |
| `v` | `?(float[])` | Optional | List of volume data. | getV(): ?array | setV(?array v): void |
| `p` | `?(float[])` | Optional | List of price data. | getP(): ?array | setP(?array p): void |
| `y` | `?(float[])` | Optional | List of yield data. | getY(): ?array | setY(?array y): void |
| `t` | `?(int[])` | Optional | List of timestamp in UNIX ms. | getT(): ?array | setT(?array t): void |
| `si` | `?(string[])` | Optional | List of values showing the side (Buy/sell) of each trade. List of supported values: <a target="_blank" href="https://docs.google.com/spreadsheets/d/1O3aueXSPOqo7Iuyz4PqDG6yZunHsX8BTefZ2kFk5pz4/edit?usp=sharing",>here</a> | getSi(): ?array | setSi(?array si): void |
| `cp` | `?(string[])` | Optional | List of values showing the counterparty of each trade. List of supported values: <a target="_blank" href="https://docs.google.com/spreadsheets/d/1O3aueXSPOqo7Iuyz4PqDG6yZunHsX8BTefZ2kFk5pz4/edit?usp=sharing",>here</a> | getCp(): ?array | setCp(?array cp): void |
| `rp` | `?(string[])` | Optional | List of values showing the reporting party of each trade. List of supported values: <a target="_blank" href="https://docs.google.com/spreadsheets/d/1O3aueXSPOqo7Iuyz4PqDG6yZunHsX8BTefZ2kFk5pz4/edit?usp=sharing",>here</a> | getRp(): ?array | setRp(?array rp): void |
| `ats` | `?(string[])` | Optional | ATS flag. Y or empty | getAts(): ?array | setAts(?array ats): void |
| `c` | `?(string[][])` | Optional | List of trade conditions. A comprehensive list of trade conditions code can be found <a target="_blank" href="https://docs.google.com/spreadsheets/d/1O3aueXSPOqo7Iuyz4PqDG6yZunHsX8BTefZ2kFk5pz4/edit?usp=sharing">here</a> | getC(): ?array | setC(?array c): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\BondTickDataBuilder;
use FinnhubApiLib\ApiHelper;

$bondTickData = BondTickDataBuilder::init()
    ->skip(186)
    ->count(110)
    ->total(160)
    ->v(
        [
            241.96,
            241.97,
            241.98
        ]
    )
    ->p(
        [
            26.05
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

