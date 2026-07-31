
# Economic Event

*This model accepts additional fields of type array.*

## Structure

`EconomicEvent`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `actual` | `?float` | Optional | Actual release | getActual(): ?float | setActual(?float actual): void |
| `prev` | `?float` | Optional | Previous release | getPrev(): ?float | setPrev(?float prev): void |
| `country` | `?string` | Optional | Country | getCountry(): ?string | setCountry(?string country): void |
| `unit` | `?string` | Optional | Unit | getUnit(): ?string | setUnit(?string unit): void |
| `estimate` | `?float` | Optional | Estimate | getEstimate(): ?float | setEstimate(?float estimate): void |
| `event` | `?string` | Optional | Event | getEvent(): ?string | setEvent(?string event): void |
| `impact` | `?string` | Optional | Impact level | getImpact(): ?string | setImpact(?string impact): void |
| `time` | `?string` | Optional | Release time | getTime(): ?string | setTime(?string time): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\EconomicEventBuilder;
use FinnhubApiLib\ApiHelper;

$economicEvent = EconomicEventBuilder::init()
    ->actual(238.24)
    ->prev(101.38)
    ->country('country2')
    ->unit('unit6')
    ->estimate(77.86)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

