
# Supply Chain Relationships

*This model accepts additional fields of type array.*

## Structure

`SupplyChainRelationships`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `symbol` | `?string` | Optional | symbol | getSymbol(): ?string | setSymbol(?string symbol): void |
| `data` | [`?(KeyCustomersSuppliers[])`](../../doc/models/key-customers-suppliers.md) | Optional | Key customers and suppliers. | getData(): ?array | setData(?array data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\SupplyChainRelationshipsBuilder;
use FinnhubApiLib\Models\Builders\KeyCustomersSuppliersBuilder;
use FinnhubApiLib\ApiHelper;

$supplyChainRelationships = SupplyChainRelationshipsBuilder::init()
    ->symbol('symbol2')
    ->data(
        [
            KeyCustomersSuppliersBuilder::init()
                ->symbol('symbol2')
                ->name('name0')
                ->country('country4')
                ->industry('industry0')
                ->customer(false)
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

