
# Mutual Fund Sector Exposure

*This model accepts additional fields of type array.*

## Structure

`MutualFundSectorExposure`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `symbol` | `?string` | Optional | Mutual symbol. | getSymbol(): ?string | setSymbol(?string symbol): void |
| `sectorExposure` | [`?(MutualFundSectorExposureData[])`](../../doc/models/mutual-fund-sector-exposure-data.md) | Optional | Array of sector and exposure levels. | getSectorExposure(): ?array | setSectorExposure(?array sectorExposure): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\MutualFundSectorExposureBuilder;
use FinnhubApiLib\Models\Builders\MutualFundSectorExposureDataBuilder;
use FinnhubApiLib\ApiHelper;

$mutualFundSectorExposure = MutualFundSectorExposureBuilder::init()
    ->symbol('symbol2')
    ->sectorExposure(
        [
            MutualFundSectorExposureDataBuilder::init()
                ->sector('sector0')
                ->exposure(22.48)
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            MutualFundSectorExposureDataBuilder::init()
                ->sector('sector0')
                ->exposure(22.48)
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            MutualFundSectorExposureDataBuilder::init()
                ->sector('sector0')
                ->exposure(22.48)
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

