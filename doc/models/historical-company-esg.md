
# Historical Company Esg

*This model accepts additional fields of type array.*

## Structure

`HistoricalCompanyEsg`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `symbol` | `?string` | Optional | symbol | getSymbol(): ?string | setSymbol(?string symbol): void |
| `data` | [`?(CompanyEsg2[])`](../../doc/models/company-esg-2.md) | Optional | Historical ESG data points. | getData(): ?array | setData(?array data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\HistoricalCompanyEsgBuilder;
use FinnhubApiLib\Models\Builders\CompanyEsg2Builder;
use FinnhubApiLib\ApiHelper;

$historicalCompanyEsg = HistoricalCompanyEsgBuilder::init()
    ->symbol('symbol6')
    ->data(
        [
            CompanyEsg2Builder::init()
                ->totalEsgScore(28.04)
                ->environmentScore(147.44)
                ->governanceScore(179.28)
                ->socialScore(28.92)
                ->data(ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            CompanyEsg2Builder::init()
                ->totalEsgScore(28.04)
                ->environmentScore(147.44)
                ->governanceScore(179.28)
                ->socialScore(28.92)
                ->data(ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            CompanyEsg2Builder::init()
                ->totalEsgScore(28.04)
                ->environmentScore(147.44)
                ->governanceScore(179.28)
                ->socialScore(28.92)
                ->data(ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

