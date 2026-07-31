
# Mutual Fund Country Exposure

*This model accepts additional fields of type array.*

## Structure

`MutualFundCountryExposure`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `symbol` | `?string` | Optional | Symbol. | getSymbol(): ?string | setSymbol(?string symbol): void |
| `countryExposure` | [`?(MutualFundCountryExposureData[])`](../../doc/models/mutual-fund-country-exposure-data.md) | Optional | Array of countries and and exposure levels. | getCountryExposure(): ?array | setCountryExposure(?array countryExposure): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\MutualFundCountryExposureBuilder;
use FinnhubApiLib\Models\Builders\MutualFundCountryExposureDataBuilder;
use FinnhubApiLib\ApiHelper;

$mutualFundCountryExposure = MutualFundCountryExposureBuilder::init()
    ->symbol('symbol8')
    ->countryExposure(
        [
            MutualFundCountryExposureDataBuilder::init()
                ->country('country6')
                ->exposure(12.86)
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            MutualFundCountryExposureDataBuilder::init()
                ->country('country6')
                ->exposure(12.86)
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            MutualFundCountryExposureDataBuilder::init()
                ->country('country6')
                ->exposure(12.86)
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

