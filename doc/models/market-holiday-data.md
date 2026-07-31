
# Market Holiday Data

*This model accepts additional fields of type array.*

## Structure

`MarketHolidayData`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `eventName` | `?string` | Optional | Holiday's name. | getEventName(): ?string | setEventName(?string eventName): void |
| `atDate` | `?string` | Optional | Date. | getAtDate(): ?string | setAtDate(?string atDate): void |
| `tradingHour` | `?string` | Optional | Trading hours for this day if the market is partially closed only. | getTradingHour(): ?string | setTradingHour(?string tradingHour): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\MarketHolidayDataBuilder;
use FinnhubApiLib\ApiHelper;

$marketHolidayData = MarketHolidayDataBuilder::init()
    ->eventName('eventName4')
    ->atDate('atDate0')
    ->tradingHour('tradingHour4')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

