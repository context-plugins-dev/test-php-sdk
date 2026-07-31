
# Economic Data

*This model accepts additional fields of type array.*

## Structure

`EconomicData`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `data` | [`?(EconomicDataInfo[])`](../../doc/models/economic-data-info.md) | Optional | Array of economic data for requested code. | getData(): ?array | setData(?array data): void |
| `code` | `?string` | Optional | Finnhub economic code | getCode(): ?string | setCode(?string code): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\EconomicDataBuilder;
use FinnhubApiLib\Models\Builders\EconomicDataInfoBuilder;
use FinnhubApiLib\ApiHelper;

$economicData = EconomicDataBuilder::init()
    ->data(
        [
            EconomicDataInfoBuilder::init()
                ->date('date6')
                ->value(95.62)
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            EconomicDataInfoBuilder::init()
                ->date('date6')
                ->value(95.62)
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            EconomicDataInfoBuilder::init()
                ->date('date6')
                ->value(95.62)
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->code('code2')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

