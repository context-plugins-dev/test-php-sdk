
# Earnings Calendar

*This model accepts additional fields of type array.*

## Structure

`EarningsCalendar`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `earningsCalendar` | [`?(EarningRelease[])`](../../doc/models/earning-release.md) | Optional | Array of earnings release. | getEarningsCalendar(): ?array | setEarningsCalendar(?array earningsCalendar): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\EarningsCalendarBuilder;
use FinnhubApiLib\Models\Builders\EarningReleaseBuilder;
use FinnhubApiLib\Utils\DateTimeHelper;
use FinnhubApiLib\ApiHelper;

$earningsCalendar = EarningsCalendarBuilder::init()
    ->earningsCalendar(
        [
            EarningReleaseBuilder::init()
                ->symbol('symbol8')
                ->date(DateTimeHelper::fromSimpleDate('2016-03-13'))
                ->hour('hour0')
                ->year(18)
                ->quarter(194)
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            EarningReleaseBuilder::init()
                ->symbol('symbol8')
                ->date(DateTimeHelper::fromSimpleDate('2016-03-13'))
                ->hour('hour0')
                ->year(18)
                ->quarter(194)
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            EarningReleaseBuilder::init()
                ->symbol('symbol8')
                ->date(DateTimeHelper::fromSimpleDate('2016-03-13'))
                ->hour('hour0')
                ->year(18)
                ->quarter(194)
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

