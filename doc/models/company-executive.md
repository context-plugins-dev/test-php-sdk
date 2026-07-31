
# Company Executive

*This model accepts additional fields of type array.*

## Structure

`CompanyExecutive`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `symbol` | `?string` | Optional | Company symbol. | getSymbol(): ?string | setSymbol(?string symbol): void |
| `executive` | [`?(Company[])`](../../doc/models/company.md) | Optional | Array of company's executives and members of the Board. | getExecutive(): ?array | setExecutive(?array executive): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\CompanyExecutiveBuilder;
use FinnhubApiLib\Models\Builders\CompanyBuilder;
use FinnhubApiLib\ApiHelper;

$companyExecutive = CompanyExecutiveBuilder::init()
    ->symbol('symbol0')
    ->executive(
        [
            CompanyBuilder::init()
                ->name('name0')
                ->age(94)
                ->title('title6')
                ->since('since0')
                ->sex('sex8')
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            CompanyBuilder::init()
                ->name('name0')
                ->age(94)
                ->title('title6')
                ->since('since0')
                ->sex('sex8')
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            CompanyBuilder::init()
                ->name('name0')
                ->age(94)
                ->title('title6')
                ->since('since0')
                ->sex('sex8')
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

