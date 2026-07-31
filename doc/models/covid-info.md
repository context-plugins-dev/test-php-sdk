
# Covid Info

*This model accepts additional fields of type array.*

## Structure

`CovidInfo`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `state` | `?string` | Optional | State. | getState(): ?string | setState(?string state): void |
| `case` | `?float` | Optional | Number of confirmed cases. | getCase(): ?float | setCase(?float case): void |
| `death` | `?float` | Optional | Number of confirmed deaths. | getDeath(): ?float | setDeath(?float death): void |
| `updated` | `?string` | Optional | Updated time. | getUpdated(): ?string | setUpdated(?string updated): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\CovidInfoBuilder;
use FinnhubApiLib\ApiHelper;

$covidInfo = CovidInfoBuilder::init()
    ->state('state8')
    ->case(241.82)
    ->death(196.56)
    ->updated('updated2')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

