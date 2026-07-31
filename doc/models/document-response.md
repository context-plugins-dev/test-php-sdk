
# Document Response

*This model accepts additional fields of type array.*

## Structure

`DocumentResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `documentId` | `?string` | Optional | AlphaResearch internal document id. | getDocumentId(): ?string | setDocumentId(?string documentId): void |
| `title` | `?string` | Optional | Title for this document. | getTitle(): ?string | setTitle(?string title): void |
| `hits` | `?string` | Optional | Number of hit in this document | getHits(): ?string | setHits(?string hits): void |
| `url` | `?string` | Optional | Link to render this document | getUrl(): ?string | setUrl(?string url): void |
| `format` | `?string` | Optional | Format of this document (can be html or pdf) | getFormat(): ?string | setFormat(?string format): void |
| `excerpts` | [`?(ExcerptResponse[])`](../../doc/models/excerpt-response.md) | Optional | Highlighted excerpts for this document | getExcerpts(): ?array | setExcerpts(?array excerpts): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\DocumentResponseBuilder;
use FinnhubApiLib\ApiHelper;

$documentResponse = DocumentResponseBuilder::init()
    ->documentId('documentId8')
    ->title('title6')
    ->hits('hits0')
    ->url('url4')
    ->format('format6')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

