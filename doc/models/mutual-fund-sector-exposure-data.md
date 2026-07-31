
# Mutual Fund Sector Exposure Data

*This model accepts additional fields of type array.*

## Structure

`MutualFundSectorExposureData`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `sector` | `?string` | Optional | Sector | getSector(): ?string | setSector(?string sector): void |
| `exposure` | `?float` | Optional | Percent of exposure. | getExposure(): ?float | setExposure(?float exposure): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\MutualFundSectorExposureDataBuilder;
use FinnhubApiLib\ApiHelper;

$mutualFundSectorExposureData = MutualFundSectorExposureDataBuilder::init()
    ->sector('sector8')
    ->exposure(63.9)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

