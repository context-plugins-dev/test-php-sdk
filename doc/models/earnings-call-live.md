
# Earnings Call Live

*This model accepts additional fields of type array.*

## Structure

`EarningsCallLive`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `event` | [`?(EarningsCallLiveResult[])`](../../doc/models/earnings-call-live-result.md) | Optional | Array of earnings call events that support live streaming. | getEvent(): ?array | setEvent(?array event): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\EarningsCallLiveBuilder;
use FinnhubApiLib\Models\Builders\EarningsCallLiveResultBuilder;
use FinnhubApiLib\ApiHelper;

$earningsCallLive = EarningsCallLiveBuilder::init()
    ->event(
        [
            EarningsCallLiveResultBuilder::init()
                ->symbol('symbol8')
                ->event('event0')
                ->time('time0')
                ->year(118)
                ->quarter(38)
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            EarningsCallLiveResultBuilder::init()
                ->symbol('symbol8')
                ->event('event0')
                ->time('time0')
                ->year(118)
                ->quarter(38)
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

