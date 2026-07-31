
# Index Historical Constituent

*This model accepts additional fields of type array.*

## Structure

`IndexHistoricalConstituent`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `symbol` | `?string` | Optional | Symbol | getSymbol(): ?string | setSymbol(?string symbol): void |
| `action` | `?string` | Optional | <code>add</code> or <code>remove</code>. | getAction(): ?string | setAction(?string action): void |
| `date` | `?DateTime` | Optional | Date of joining or leaving the index. | getDate(): ?\DateTime | setDate(?\DateTime date): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\IndexHistoricalConstituentBuilder;
use FinnhubApiLib\Utils\DateTimeHelper;
use FinnhubApiLib\ApiHelper;

$indexHistoricalConstituent = IndexHistoricalConstituentBuilder::init()
    ->symbol('symbol8')
    ->action('action2')
    ->date(DateTimeHelper::fromSimpleDate('2016-03-13'))
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

