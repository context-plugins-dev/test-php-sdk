
# Bank Branch Res

*This model accepts additional fields of type array.*

## Structure

`BankBranchRes`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `data` | [`?(BankBranchData[])`](../../doc/models/bank-branch-data.md) | Optional | Array of branches. | getData(): ?array | setData(?array data): void |
| `symbol` | `?string` | Optional | Symbol | getSymbol(): ?string | setSymbol(?string symbol): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\BankBranchResBuilder;
use FinnhubApiLib\Models\Builders\BankBranchDataBuilder;
use FinnhubApiLib\ApiHelper;

$bankBranchRes = BankBranchResBuilder::init()
    ->data(
        [
            BankBranchDataBuilder::init()
                ->branchId('branchId2')
                ->address('address6')
                ->state('state6')
                ->zipCode('zipCode2')
                ->date('date6')
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->symbol('symbol2')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

