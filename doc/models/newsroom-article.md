
# Newsroom Article

*This model accepts additional fields of type array.*

## Structure

`NewsroomArticle`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `atDate` | `?string` | Optional | Published time in <code>YYYY-MM-DD HH:MM:SS</code> format (EST timezone). | getAtDate(): ?string | setAtDate(?string atDate): void |
| `title` | `?string` | Optional | Title. | getTitle(): ?string | setTitle(?string title): void |
| `fullText` | `?string` | Optional | URL to download the full text data. | getFullText(): ?string | setFullText(?string fullText): void |
| `url` | `?string` | Optional | Original URL. | getUrl(): ?string | setUrl(?string url): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\NewsroomArticleBuilder;
use FinnhubApiLib\ApiHelper;

$newsroomArticle = NewsroomArticleBuilder::init()
    ->atDate('atDate2')
    ->title('title2')
    ->fullText('fullText4')
    ->url('url0')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

