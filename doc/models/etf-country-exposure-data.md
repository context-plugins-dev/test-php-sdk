
# Etf Country Exposure Data

*This model accepts additional fields of type array.*

## Structure

`EtfCountryExposureData`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `country` | `?string` | Optional | Country | getCountry(): ?string | setCountry(?string country): void |
| `exposure` | `?float` | Optional | Percent of exposure. | getExposure(): ?float | setExposure(?float exposure): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\EtfCountryExposureDataBuilder;
use FinnhubApiLib\ApiHelper;

$etfCountryExposureData = EtfCountryExposureDataBuilder::init()
    ->country('country0')
    ->exposure(84.2)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

