
# Indicator

*This model accepts additional fields of type array.*

## Structure

`Indicator`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `buy` | `?int` | Optional | Number of buy signals | getBuy(): ?int | setBuy(?int buy): void |
| `neutral` | `?int` | Optional | Number of neutral signals | getNeutral(): ?int | setNeutral(?int neutral): void |
| `sell` | `?int` | Optional | Number of sell signals | getSell(): ?int | setSell(?int sell): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\IndicatorBuilder;
use FinnhubApiLib\ApiHelper;

$indicator = IndicatorBuilder::init()
    ->buy(28)
    ->neutral(206)
    ->sell(26)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

