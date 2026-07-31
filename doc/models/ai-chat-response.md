
# Ai Chat Response

*This model accepts additional fields of type array.*

## Structure

`AiChatResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `chatId` | `?string` | Optional | Chat ID. | getChatId(): ?string | setChatId(?string chatId): void |
| `content` | `?string` | Optional | Response text. | getContent(): ?string | setContent(?string content): void |
| `querySummary` | `?string` | Optional | Query summary | getQuerySummary(): ?string | setQuerySummary(?string querySummary): void |
| `relatedQueries` | `?(array[])` | Optional | Related queries. | getRelatedQueries(): ?array | setRelatedQueries(?array relatedQueries): void |
| `tickers` | `?(array[])` | Optional | List of tickers mentioned. | getTickers(): ?array | setTickers(?array tickers): void |
| `sources` | `?(array[])` | Optional | Sources. | getSources(): ?array | setSources(?array sources): void |
| `widgets` | `?(array[])` | Optional | Widgets. | getWidgets(): ?array | setWidgets(?array widgets): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\AiChatResponseBuilder;
use FinnhubApiLib\ApiHelper;

$aiChatResponse = AiChatResponseBuilder::init()
    ->chatId('chatId6')
    ->content('content0')
    ->querySummary('querySummary2')
    ->relatedQueries(
        [
            ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'),
            ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'),
            ApiHelper::deserialize('{"key1":"val1","key2":"val2"}')
        ]
    )
    ->tickers(
        [
            ApiHelper::deserialize('{"key1":"val1","key2":"val2"}')
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

