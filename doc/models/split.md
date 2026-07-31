
# Split

*This model accepts additional fields of type array.*

## Structure

`Split`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `symbol` | `?string` | Optional | Symbol. | getSymbol(): ?string | setSymbol(?string symbol): void |
| `date` | `?DateTime` | Optional | Split date. | getDate(): ?\DateTime | setDate(?\DateTime date): void |
| `fromFactor` | `?float` | Optional | From factor. | getFromFactor(): ?float | setFromFactor(?float fromFactor): void |
| `toFactor` | `?float` | Optional | To factor. | getToFactor(): ?float | setToFactor(?float toFactor): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\SplitBuilder;
use FinnhubApiLib\Utils\DateTimeHelper;
use FinnhubApiLib\ApiHelper;

$split = SplitBuilder::init()
    ->symbol('symbol0')
    ->date(DateTimeHelper::fromSimpleDate('2016-03-13'))
    ->fromFactor(66.4)
    ->toFactor(120.12)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

