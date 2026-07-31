
# Excerpt Response

*This model accepts additional fields of type array.*

## Structure

`ExcerptResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `content` | `?string` | Optional | Highlighted content | getContent(): ?string | setContent(?string content): void |
| `snippetId` | `?string` | Optional | Location of the content in the rendered document | getSnippetId(): ?string | setSnippetId(?string snippetId): void |
| `startOffset` | `?string` | Optional | Start offset of highlighted content | getStartOffset(): ?string | setStartOffset(?string startOffset): void |
| `endOffset` | `?string` | Optional | End offset of highlighted content | getEndOffset(): ?string | setEndOffset(?string endOffset): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\ExcerptResponseBuilder;
use FinnhubApiLib\ApiHelper;

$excerptResponse = ExcerptResponseBuilder::init()
    ->content('content4')
    ->snippetId('snippetId2')
    ->startOffset('startOffset8')
    ->endOffset('endOffset8')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

