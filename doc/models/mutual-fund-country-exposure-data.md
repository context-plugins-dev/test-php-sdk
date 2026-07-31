
# Mutual Fund Country Exposure Data

*This model accepts additional fields of type array.*

## Structure

`MutualFundCountryExposureData`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `country` | `?string` | Optional | Country | getCountry(): ?string | setCountry(?string country): void |
| `exposure` | `?float` | Optional | Percent of exposure. | getExposure(): ?float | setExposure(?float exposure): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\MutualFundCountryExposureDataBuilder;
use FinnhubApiLib\ApiHelper;

$mutualFundCountryExposureData = MutualFundCountryExposureDataBuilder::init()
    ->country('country0')
    ->exposure(167.1)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

