
# Market Cap Data

*This model accepts additional fields of type array.*

## Structure

`MarketCapData`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `atDate` | `?string` | Optional | Date of the reading | getAtDate(): ?string | setAtDate(?string atDate): void |
| `marketCapitalization` | `?float` | Optional | Value | getMarketCapitalization(): ?float | setMarketCapitalization(?float marketCapitalization): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\MarketCapDataBuilder;
use FinnhubApiLib\ApiHelper;

$marketCapData = MarketCapDataBuilder::init()
    ->atDate('atDate4')
    ->marketCapitalization(199.96)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

