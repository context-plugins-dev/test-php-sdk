
# Quote

*This model accepts additional fields of type array.*

## Structure

`Quote`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `o` | `?float` | Optional | Open price of the day | getO(): ?float | setO(?float o): void |
| `h` | `?float` | Optional | High price of the day | getH(): ?float | setH(?float h): void |
| `l` | `?float` | Optional | Low price of the day | getL(): ?float | setL(?float l): void |
| `c` | `?float` | Optional | Current price | getC(): ?float | setC(?float c): void |
| `pc` | `?float` | Optional | Previous close price | getPc(): ?float | setPc(?float pc): void |
| `d` | `?float` | Optional | Change | getD(): ?float | setD(?float d): void |
| `dp` | `?float` | Optional | Percent change | getDp(): ?float | setDp(?float dp): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\QuoteBuilder;
use FinnhubApiLib\ApiHelper;

$quote = QuoteBuilder::init()
    ->o(206.46)
    ->h(100.46)
    ->l(167.18)
    ->c(72.88)
    ->pc(195.64)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

