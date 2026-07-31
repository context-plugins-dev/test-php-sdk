
# Newsroom

*This model accepts additional fields of type array.*

## Structure

`Newsroom`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `symbol` | `?string` | Optional | Company symbol. | getSymbol(): ?string | setSymbol(?string symbol): void |
| `data` | [`?(NewsroomArticle[])`](../../doc/models/newsroom-article.md) | Optional | Array of articles. | getData(): ?array | setData(?array data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\NewsroomBuilder;
use FinnhubApiLib\Models\Builders\NewsroomArticleBuilder;
use FinnhubApiLib\ApiHelper;

$newsroom = NewsroomBuilder::init()
    ->symbol('symbol8')
    ->data(
        [
            NewsroomArticleBuilder::init()
                ->atDate('atDate6')
                ->title('title6')
                ->fullText('fullText8')
                ->url('url4')
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            NewsroomArticleBuilder::init()
                ->atDate('atDate6')
                ->title('title6')
                ->fullText('fullText8')
                ->url('url4')
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            NewsroomArticleBuilder::init()
                ->atDate('atDate6')
                ->title('title6')
                ->fullText('fullText8')
                ->url('url4')
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

