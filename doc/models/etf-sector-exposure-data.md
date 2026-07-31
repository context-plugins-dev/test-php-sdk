
# Etf Sector Exposure Data

*This model accepts additional fields of type array.*

## Structure

`EtfSectorExposureData`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `industry` | `?string` | Optional | Industry | getIndustry(): ?string | setIndustry(?string industry): void |
| `exposure` | `?float` | Optional | Percent of exposure. | getExposure(): ?float | setExposure(?float exposure): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\EtfSectorExposureDataBuilder;
use FinnhubApiLib\ApiHelper;

$etfSectorExposureData = EtfSectorExposureDataBuilder::init()
    ->industry('industry4')
    ->exposure(118.32)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

