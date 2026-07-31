
# Transcript Content

*This model accepts additional fields of type array.*

## Structure

`TranscriptContent`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `name` | `?string` | Optional | Speaker's name | getName(): ?string | setName(?string name): void |
| `speech` | `?(string[])` | Optional | Speaker's speech | getSpeech(): ?array | setSpeech(?array speech): void |
| `session` | `?string` | Optional | Earnings calls section (management discussion or Q&A) | getSession(): ?string | setSession(?string session): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\TranscriptContentBuilder;
use FinnhubApiLib\ApiHelper;

$transcriptContent = TranscriptContentBuilder::init()
    ->name('name4')
    ->speech(
        [
            'speech1',
            'speech2',
            'speech3'
        ]
    )
    ->session('session6')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

