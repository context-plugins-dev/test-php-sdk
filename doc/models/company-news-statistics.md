
# Company News Statistics

*This model accepts additional fields of type array.*

## Structure

`CompanyNewsStatistics`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `articlesInLastWeek` | `?int` | Optional | - | getArticlesInLastWeek(): ?int | setArticlesInLastWeek(?int articlesInLastWeek): void |
| `buzz` | `?float` | Optional | - | getBuzz(): ?float | setBuzz(?float buzz): void |
| `weeklyAverage` | `?float` | Optional | - | getWeeklyAverage(): ?float | setWeeklyAverage(?float weeklyAverage): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\CompanyNewsStatisticsBuilder;
use FinnhubApiLib\ApiHelper;

$companyNewsStatistics = CompanyNewsStatisticsBuilder::init()
    ->articlesInLastWeek(100)
    ->buzz(229.48)
    ->weeklyAverage(130.96)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

