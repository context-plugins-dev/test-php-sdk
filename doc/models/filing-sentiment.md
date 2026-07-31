
# Filing Sentiment

*This model accepts additional fields of type array.*

## Structure

`FilingSentiment`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `negative` | `?float` | Optional | % of negative words in the filing. | getNegative(): ?float | setNegative(?float negative): void |
| `positive` | `?float` | Optional | % of positive words in the filing. | getPositive(): ?float | setPositive(?float positive): void |
| `polarity` | `?float` | Optional | % of polarity words in the filing. | getPolarity(): ?float | setPolarity(?float polarity): void |
| `litigious` | `?float` | Optional | % of litigious words in the filing. | getLitigious(): ?float | setLitigious(?float litigious): void |
| `uncertainty` | `?float` | Optional | % of uncertainty words in the filing. | getUncertainty(): ?float | setUncertainty(?float uncertainty): void |
| `constraining` | `?float` | Optional | % of constraining words in the filing. | getConstraining(): ?float | setConstraining(?float constraining): void |
| `modalWeak` | `?float` | Optional | % of modal-weak words in the filing. | getModalWeak(): ?float | setModalWeak(?float modalWeak): void |
| `modalStrong` | `?float` | Optional | % of modal-strong words in the filing. | getModalStrong(): ?float | setModalStrong(?float modalStrong): void |
| `modalModerate` | `?float` | Optional | % of modal-moderate words in the filing. | getModalModerate(): ?float | setModalModerate(?float modalModerate): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\FilingSentimentBuilder;
use FinnhubApiLib\ApiHelper;

$filingSentiment = FilingSentimentBuilder::init()
    ->negative(14.62)
    ->positive(134.3)
    ->polarity(33.12)
    ->litigious(170.44)
    ->uncertainty(205.84)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

