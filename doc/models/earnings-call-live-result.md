
# Earnings Call Live Result

*This model accepts additional fields of type array.*

## Structure

`EarningsCallLiveResult`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `symbol` | `?string` | Optional | Symbol. | getSymbol(): ?string | setSymbol(?string symbol): void |
| `event` | `?string` | Optional | Event name. | getEvent(): ?string | setEvent(?string event): void |
| `time` | `?string` | Optional | Date time in UTC. | getTime(): ?string | setTime(?string time): void |
| `year` | `?int` | Optional | Earnings year. | getYear(): ?int | setYear(?int year): void |
| `quarter` | `?int` | Optional | Earnings quarter. | getQuarter(): ?int | setQuarter(?int quarter): void |
| `liveAudio` | `?string` | Optional | Live audio streaming file. | getLiveAudio(): ?string | setLiveAudio(?string liveAudio): void |
| `recording` | `?string` | Optional | Recoding in mp3 format. | getRecording(): ?string | setRecording(?string recording): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\EarningsCallLiveResultBuilder;
use FinnhubApiLib\ApiHelper;

$earningsCallLiveResult = EarningsCallLiveResultBuilder::init()
    ->symbol('symbol8')
    ->event('event0')
    ->time('time0')
    ->year(36)
    ->quarter(140)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

