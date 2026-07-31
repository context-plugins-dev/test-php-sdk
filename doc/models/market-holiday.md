
# Market Holiday

*This model accepts additional fields of type array.*

## Structure

`MarketHoliday`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `timezone` | `?string` | Optional | Timezone. | getTimezone(): ?string | setTimezone(?string timezone): void |
| `exchange` | `?string` | Optional | Exchange. | getExchange(): ?string | setExchange(?string exchange): void |
| `data` | [`?(MarketHolidayData[])`](../../doc/models/market-holiday-data.md) | Optional | Array of holidays. | getData(): ?array | setData(?array data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\MarketHolidayBuilder;
use FinnhubApiLib\Models\Builders\MarketHolidayDataBuilder;
use FinnhubApiLib\ApiHelper;

$marketHoliday = MarketHolidayBuilder::init()
    ->timezone('timezone2')
    ->exchange('exchange2')
    ->data(
        [
            MarketHolidayDataBuilder::init()
                ->eventName('eventName0')
                ->atDate('atDate6')
                ->tradingHour('tradingHour0')
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            MarketHolidayDataBuilder::init()
                ->eventName('eventName0')
                ->atDate('atDate6')
                ->tradingHour('tradingHour0')
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

