
# Earnings Call Transcripts

*This model accepts additional fields of type array.*

## Structure

`EarningsCallTranscripts`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `symbol` | `?string` | Optional | Company symbol. | getSymbol(): ?string | setSymbol(?string symbol): void |
| `transcript` | [`?(TranscriptContent[])`](../../doc/models/transcript-content.md) | Optional | Transcript content. | getTranscript(): ?array | setTranscript(?array transcript): void |
| `participant` | [`?(TranscriptParticipant[])`](../../doc/models/transcript-participant.md) | Optional | Participant list | getParticipant(): ?array | setParticipant(?array participant): void |
| `audio` | `?string` | Optional | Audio link. | getAudio(): ?string | setAudio(?string audio): void |
| `id` | `?string` | Optional | Transcript's ID. | getId(): ?string | setId(?string id): void |
| `title` | `?string` | Optional | Title. | getTitle(): ?string | setTitle(?string title): void |
| `time` | `?string` | Optional | Time of the event. | getTime(): ?string | setTime(?string time): void |
| `year` | `?int` | Optional | Year of earnings result in the case of earnings call transcript. | getYear(): ?int | setYear(?int year): void |
| `quarter` | `?int` | Optional | Quarter of earnings result in the case of earnings call transcript. | getQuarter(): ?int | setQuarter(?int quarter): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\EarningsCallTranscriptsBuilder;
use FinnhubApiLib\Models\Builders\TranscriptContentBuilder;
use FinnhubApiLib\ApiHelper;
use FinnhubApiLib\Models\Builders\TranscriptParticipantBuilder;

$earningsCallTranscripts = EarningsCallTranscriptsBuilder::init()
    ->symbol('symbol0')
    ->transcript(
        [
            TranscriptContentBuilder::init()
                ->name('name8')
                ->speech(
                    [
                        'speech5'
                    ]
                )
                ->session('session0')
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            TranscriptContentBuilder::init()
                ->name('name8')
                ->speech(
                    [
                        'speech5'
                    ]
                )
                ->session('session0')
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            TranscriptContentBuilder::init()
                ->name('name8')
                ->speech(
                    [
                        'speech5'
                    ]
                )
                ->session('session0')
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->participant(
        [
            TranscriptParticipantBuilder::init()
                ->name('name6')
                ->description('description6')
                ->role('role0')
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            TranscriptParticipantBuilder::init()
                ->name('name6')
                ->description('description6')
                ->role('role0')
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            TranscriptParticipantBuilder::init()
                ->name('name6')
                ->description('description6')
                ->role('role0')
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->audio('audio0')
    ->id('id8')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

