
# Sec Sentiment Analysis

*This model accepts additional fields of type array.*

## Structure

`SecSentimentAnalysis`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `accessNumber` | `?string` | Optional | Access number. | getAccessNumber(): ?string | setAccessNumber(?string accessNumber): void |
| `symbol` | `?string` | Optional | Symbol. | getSymbol(): ?string | setSymbol(?string symbol): void |
| `cik` | `?string` | Optional | CIK. | getCik(): ?string | setCik(?string cik): void |
| `sentiment` | [`?FilingSentiment`](../../doc/models/filing-sentiment.md) | Optional | - | getSentiment(): ?FilingSentiment | setSentiment(?FilingSentiment sentiment): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\SecSentimentAnalysisBuilder;
use FinnhubApiLib\Models\Builders\FilingSentimentBuilder;
use FinnhubApiLib\ApiHelper;

$secSentimentAnalysis = SecSentimentAnalysisBuilder::init()
    ->accessNumber('accessNumber4')
    ->symbol('symbol0')
    ->cik('cik0')
    ->sentiment(
        FilingSentimentBuilder::init()
            ->negative(0.52)
            ->positive(119.16)
            ->polarity(17.98)
            ->litigious(155.3)
            ->uncertainty(190.7)
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

