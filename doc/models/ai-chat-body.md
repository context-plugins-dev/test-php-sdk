
# Ai Chat Body

*This model accepts additional fields of type array.*

## Structure

`AiChatBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `messages` | [`AiChatMessage[]`](../../doc/models/ai-chat-message.md) | Required | Messages | getMessages(): array | setMessages(array messages): void |
| `stream` | `?bool` | Optional | Stream responses | getStream(): ?bool | setStream(?bool stream): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\AiChatBodyBuilder;
use FinnhubApiLib\Models\Builders\AiChatMessageBuilder;
use FinnhubApiLib\ApiHelper;

$aiChatBody = AiChatBodyBuilder::init(
    [
        AiChatMessageBuilder::init()
            ->role('role2')
            ->content('content2')
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    ]
)
    ->stream(false)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

