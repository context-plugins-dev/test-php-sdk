
# Company Esg 2

*This model accepts additional fields of type array.*

## Structure

`CompanyEsg2`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `totalEsgScore` | `?float` | Optional | Total ESG Score | getTotalEsgScore(): ?float | setTotalEsgScore(?float totalEsgScore): void |
| `environmentScore` | `?float` | Optional | Environment Score | getEnvironmentScore(): ?float | setEnvironmentScore(?float environmentScore): void |
| `governanceScore` | `?float` | Optional | Governance Score | getGovernanceScore(): ?float | setGovernanceScore(?float governanceScore): void |
| `socialScore` | `?float` | Optional | Social Score | getSocialScore(): ?float | setSocialScore(?float socialScore): void |
| `data` | `?array` | Optional | - | getData(): ?array | setData(?array data): void |
| `period` | `?string` | Optional | Period | getPeriod(): ?string | setPeriod(?string period): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\CompanyEsg2Builder;
use FinnhubApiLib\ApiHelper;

$companyEsg2 = CompanyEsg2Builder::init()
    ->totalEsgScore(31.74)
    ->environmentScore(168.34)
    ->governanceScore(119.5)
    ->socialScore(30.86)
    ->data(ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

