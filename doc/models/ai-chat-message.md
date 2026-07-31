
# Ai Chat Message

*This model accepts additional fields of type array.*

## Structure

`AiChatMessage`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `role` | `?string` | Optional | Role system/user | getRole(): ?string | setRole(?string role): void |
| `content` | `?string` | Optional | Content | getContent(): ?string | setContent(?string content): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\AiChatMessageBuilder;
use FinnhubApiLib\ApiHelper;

$aiChatMessage = AiChatMessageBuilder::init()
    ->role('role0')
    ->content('content0')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

