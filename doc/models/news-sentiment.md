
# News Sentiment

*This model accepts additional fields of type array.*

## Structure

`NewsSentiment`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `buzz` | [`?CompanyNewsStatistics`](../../doc/models/company-news-statistics.md) | Optional | - | getBuzz(): ?CompanyNewsStatistics | setBuzz(?CompanyNewsStatistics buzz): void |
| `companyNewsScore` | `?float` | Optional | News score. | getCompanyNewsScore(): ?float | setCompanyNewsScore(?float companyNewsScore): void |
| `sectorAverageBullishPercent` | `?float` | Optional | Sector average bullish percent. | getSectorAverageBullishPercent(): ?float | setSectorAverageBullishPercent(?float sectorAverageBullishPercent): void |
| `sectorAverageNewsScore` | `?float` | Optional | Sectore average score. | getSectorAverageNewsScore(): ?float | setSectorAverageNewsScore(?float sectorAverageNewsScore): void |
| `sentiment` | [`?Sentiment`](../../doc/models/sentiment.md) | Optional | - | getSentiment(): ?Sentiment | setSentiment(?Sentiment sentiment): void |
| `symbol` | `?string` | Optional | Requested symbol. | getSymbol(): ?string | setSymbol(?string symbol): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\NewsSentimentBuilder;
use FinnhubApiLib\Models\Builders\CompanyNewsStatisticsBuilder;
use FinnhubApiLib\ApiHelper;
use FinnhubApiLib\Models\Builders\SentimentBuilder;

$newsSentiment = NewsSentimentBuilder::init()
    ->buzz(
        CompanyNewsStatisticsBuilder::init()
            ->articlesInLastWeek(36)
            ->buzz(58.6)
            ->weeklyAverage(45.84)
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    )
    ->companyNewsScore(140.58)
    ->sectorAverageBullishPercent(199.08)
    ->sectorAverageNewsScore(68.66)
    ->sentiment(
        SentimentBuilder::init()
            ->bearishPercent(214.1)
            ->bullishPercent(4.86)
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

