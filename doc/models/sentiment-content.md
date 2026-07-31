
# Sentiment Content

*This model accepts additional fields of type array.*

## Structure

`SentimentContent`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `mention` | `?int` | Optional | Number of mentions | getMention(): ?int | setMention(?int mention): void |
| `positiveMention` | `?int` | Optional | Number of positive mentions | getPositiveMention(): ?int | setPositiveMention(?int positiveMention): void |
| `negativeMention` | `?int` | Optional | Number of negative mentions | getNegativeMention(): ?int | setNegativeMention(?int negativeMention): void |
| `positiveScore` | `?float` | Optional | Positive score. Range 0-1 | getPositiveScore(): ?float | setPositiveScore(?float positiveScore): void |
| `negativeScore` | `?float` | Optional | Negative score. Range 0-1 | getNegativeScore(): ?float | setNegativeScore(?float negativeScore): void |
| `score` | `?float` | Optional | Final score. Range: -1 to 1 with 1 is very positive and -1 is very negative | getScore(): ?float | setScore(?float score): void |
| `atTime` | `?string` | Optional | Period. | getAtTime(): ?string | setAtTime(?string atTime): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\SentimentContentBuilder;
use FinnhubApiLib\ApiHelper;

$sentimentContent = SentimentContentBuilder::init()
    ->mention(216)
    ->positiveMention(138)
    ->negativeMention(72)
    ->positiveScore(13.18)
    ->negativeScore(146.46)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

