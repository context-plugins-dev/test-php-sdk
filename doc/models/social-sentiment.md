
# Social Sentiment

*This model accepts additional fields of type array.*

## Structure

`SocialSentiment`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `symbol` | `?string` | Optional | Company symbol. | getSymbol(): ?string | setSymbol(?string symbol): void |
| `data` | [`?(SentimentContent[])`](../../doc/models/sentiment-content.md) | Optional | Sentiment data. | getData(): ?array | setData(?array data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\SocialSentimentBuilder;
use FinnhubApiLib\Models\Builders\SentimentContentBuilder;
use FinnhubApiLib\ApiHelper;

$socialSentiment = SocialSentimentBuilder::init()
    ->symbol('symbol2')
    ->data(
        [
            SentimentContentBuilder::init()
                ->mention(76)
                ->positiveMention(174)
                ->negativeMention(108)
                ->positiveScore(123.62)
                ->negativeScore(0.9)
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            SentimentContentBuilder::init()
                ->mention(76)
                ->positiveMention(174)
                ->negativeMention(108)
                ->positiveScore(123.62)
                ->negativeScore(0.9)
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            SentimentContentBuilder::init()
                ->mention(76)
                ->positiveMention(174)
                ->negativeMention(108)
                ->positiveScore(123.62)
                ->negativeScore(0.9)
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

