
# Et Fs Country Exposure

*This model accepts additional fields of type array.*

## Structure

`EtFsCountryExposure`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `symbol` | `?string` | Optional | ETF symbol. | getSymbol(): ?string | setSymbol(?string symbol): void |
| `countryExposure` | [`?(EtfCountryExposureData[])`](../../doc/models/etf-country-exposure-data.md) | Optional | Array of countries and and exposure levels. | getCountryExposure(): ?array | setCountryExposure(?array countryExposure): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\EtFsCountryExposureBuilder;
use FinnhubApiLib\Models\Builders\EtfCountryExposureDataBuilder;
use FinnhubApiLib\ApiHelper;

$etFsCountryExposure = EtFsCountryExposureBuilder::init()
    ->symbol('symbol6')
    ->countryExposure(
        [
            EtfCountryExposureDataBuilder::init()
                ->country('country6')
                ->exposure(12.86)
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

