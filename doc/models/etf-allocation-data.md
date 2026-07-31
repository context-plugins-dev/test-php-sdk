
# Etf Allocation Data

*This model accepts additional fields of type array.*

## Structure

`EtfAllocationData`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `largeBlend` | `?float` | Optional | Percentage of stocks classified as Large Blend. | getLargeBlend(): ?float | setLargeBlend(?float largeBlend): void |
| `largeGrowth` | `?float` | Optional | Percentage of stocks classified as Large Growth. | getLargeGrowth(): ?float | setLargeGrowth(?float largeGrowth): void |
| `largeValue` | `?float` | Optional | Percentage of stocks classified as Large Value. | getLargeValue(): ?float | setLargeValue(?float largeValue): void |
| `midBlend` | `?float` | Optional | Percentage of stocks classified as Mid-cap Blend. | getMidBlend(): ?float | setMidBlend(?float midBlend): void |
| `midGrowth` | `?float` | Optional | Percentage of stocks classified as Mid-cap Growth. | getMidGrowth(): ?float | setMidGrowth(?float midGrowth): void |
| `midValue` | `?float` | Optional | Percentage of stocks classified as Mid-cap Value. | getMidValue(): ?float | setMidValue(?float midValue): void |
| `smallBlend` | `?float` | Optional | Percentage of stocks classified as Small-cap Blend. | getSmallBlend(): ?float | setSmallBlend(?float smallBlend): void |
| `smallGrowth` | `?float` | Optional | Percentage of stocks classified as Small-cap Growth. | getSmallGrowth(): ?float | setSmallGrowth(?float smallGrowth): void |
| `smallValue` | `?float` | Optional | Percentage of stocks classified as Small-cap Value. | getSmallValue(): ?float | setSmallValue(?float smallValue): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\EtfAllocationDataBuilder;
use FinnhubApiLib\ApiHelper;

$etfAllocationData = EtfAllocationDataBuilder::init()
    ->largeBlend(242.56)
    ->largeGrowth(209.42)
    ->largeValue(89.4)
    ->midBlend(11.32)
    ->midGrowth(40.48)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

