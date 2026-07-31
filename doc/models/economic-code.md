
# Economic Code

*This model accepts additional fields of type array.*

## Structure

`EconomicCode`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `code` | `?string` | Optional | Finnhub economic code used to get historical data | getCode(): ?string | setCode(?string code): void |
| `country` | `?string` | Optional | Country | getCountry(): ?string | setCountry(?string country): void |
| `name` | `?string` | Optional | Indicator name | getName(): ?string | setName(?string name): void |
| `unit` | `?string` | Optional | Unit | getUnit(): ?string | setUnit(?string unit): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\EconomicCodeBuilder;
use FinnhubApiLib\ApiHelper;

$economicCode = EconomicCodeBuilder::init()
    ->code('code8')
    ->country('country4')
    ->name('name0')
    ->unit('unit8')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

