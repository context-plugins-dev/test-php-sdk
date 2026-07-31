
# Ipo Calendar

*This model accepts additional fields of type array.*

## Structure

`IpoCalendar`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `ipoCalendar` | [`?(IpoEvent[])`](../../doc/models/ipo-event.md) | Optional | Array of IPO events. | getIpoCalendar(): ?array | setIpoCalendar(?array ipoCalendar): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\IpoCalendarBuilder;
use FinnhubApiLib\Models\Builders\IpoEventBuilder;
use FinnhubApiLib\Utils\DateTimeHelper;
use FinnhubApiLib\ApiHelper;

$ipoCalendar = IpoCalendarBuilder::init()
    ->ipoCalendar(
        [
            IpoEventBuilder::init()
                ->symbol('symbol2')
                ->date(DateTimeHelper::fromSimpleDate('2016-03-13'))
                ->exchange('exchange4')
                ->name('name0')
                ->status('status2')
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

