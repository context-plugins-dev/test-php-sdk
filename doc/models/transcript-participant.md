
# Transcript Participant

*This model accepts additional fields of type array.*

## Structure

`TranscriptParticipant`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `name` | `?string` | Optional | Participant's name | getName(): ?string | setName(?string name): void |
| `description` | `?string` | Optional | Participant's description | getDescription(): ?string | setDescription(?string description): void |
| `role` | `?string` | Optional | Whether the speak is a company's executive or an analyst | getRole(): ?string | setRole(?string role): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\TranscriptParticipantBuilder;
use FinnhubApiLib\ApiHelper;

$transcriptParticipant = TranscriptParticipantBuilder::init()
    ->name('name4')
    ->description('description4')
    ->role('role2')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

