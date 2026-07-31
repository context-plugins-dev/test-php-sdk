
# Et Fs Allocation

*This model accepts additional fields of type array.*

## Structure

`EtFsAllocation`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `symbol` | `?string` | Optional | ETF symbol. | getSymbol(): ?string | setSymbol(?string symbol): void |
| `data` | [`?EtfAllocationData`](../../doc/models/etf-allocation-data.md) | Optional | - | getData(): ?EtfAllocationData | setData(?EtfAllocationData data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\EtFsAllocationBuilder;
use FinnhubApiLib\Models\Builders\EtfAllocationDataBuilder;
use FinnhubApiLib\ApiHelper;

$etFsAllocation = EtFsAllocationBuilder::init()
    ->symbol('symbol6')
    ->data(
        EtfAllocationDataBuilder::init()
            ->largeBlend(181.78)
            ->largeGrowth(14.2)
            ->largeValue(28.62)
            ->midBlend(183.9)
            ->midGrowth(235.7)
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

