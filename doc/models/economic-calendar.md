
# Economic Calendar

*This model accepts additional fields of type array.*

## Structure

`EconomicCalendar`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `economicCalendar` | [`?(EconomicEvent[])`](../../doc/models/economic-event.md) | Optional | Array of economic events. | getEconomicCalendar(): ?array | setEconomicCalendar(?array economicCalendar): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\EconomicCalendarBuilder;
use FinnhubApiLib\Models\Builders\EconomicEventBuilder;
use FinnhubApiLib\ApiHelper;

$economicCalendar = EconomicCalendarBuilder::init()
    ->economicCalendar(
        [
            EconomicEventBuilder::init()
                ->actual(180.92)
                ->prev(97.3)
                ->country('country0')
                ->unit('unit4')
                ->estimate(120.82)
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            EconomicEventBuilder::init()
                ->actual(180.92)
                ->prev(97.3)
                ->country('country0')
                ->unit('unit4')
                ->estimate(120.82)
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

