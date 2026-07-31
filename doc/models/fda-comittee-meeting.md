
# Fda Comittee Meeting

*This model accepts additional fields of type array.*

## Structure

`FdaComitteeMeeting`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `fromDate` | `?string` | Optional | Start time of the event in EST. | getFromDate(): ?string | setFromDate(?string fromDate): void |
| `toDate` | `?string` | Optional | End time of the event in EST. | getToDate(): ?string | setToDate(?string toDate): void |
| `eventDescription` | `?string` | Optional | Event's description. | getEventDescription(): ?string | setEventDescription(?string eventDescription): void |
| `url` | `?string` | Optional | URL. | getUrl(): ?string | setUrl(?string url): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\FdaComitteeMeetingBuilder;
use FinnhubApiLib\ApiHelper;

$fdaComitteeMeeting = FdaComitteeMeetingBuilder::init()
    ->fromDate('fromDate4')
    ->toDate('toDate4')
    ->eventDescription('eventDescription0')
    ->url('url6')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

