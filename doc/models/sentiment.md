
# Sentiment

*This model accepts additional fields of type array.*

## Structure

`Sentiment`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `bearishPercent` | `?float` | Optional | - | getBearishPercent(): ?float | setBearishPercent(?float bearishPercent): void |
| `bullishPercent` | `?float` | Optional | - | getBullishPercent(): ?float | setBullishPercent(?float bullishPercent): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\SentimentBuilder;
use FinnhubApiLib\ApiHelper;

$sentiment = SentimentBuilder::init()
    ->bearishPercent(214.1)
    ->bullishPercent(4.86)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

