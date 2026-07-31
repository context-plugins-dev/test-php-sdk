
# Company Esg

*This model accepts additional fields of type array.*

## Structure

`CompanyEsg`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `symbol` | `?string` | Optional | symbol | getSymbol(): ?string | setSymbol(?string symbol): void |
| `totalEsgScore` | `?float` | Optional | Total ESG Score | getTotalEsgScore(): ?float | setTotalEsgScore(?float totalEsgScore): void |
| `environmentScore` | `?float` | Optional | Environment Score | getEnvironmentScore(): ?float | setEnvironmentScore(?float environmentScore): void |
| `governanceScore` | `?float` | Optional | Governance Score | getGovernanceScore(): ?float | setGovernanceScore(?float governanceScore): void |
| `socialScore` | `?float` | Optional | Social Score | getSocialScore(): ?float | setSocialScore(?float socialScore): void |
| `data` | `?array` | Optional | - | getData(): ?array | setData(?array data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\CompanyEsgBuilder;
use FinnhubApiLib\ApiHelper;

$companyEsg = CompanyEsgBuilder::init()
    ->symbol('symbol4')
    ->totalEsgScore(152.84)
    ->environmentScore(222.56)
    ->governanceScore(254.4)
    ->socialScore(104.04)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

