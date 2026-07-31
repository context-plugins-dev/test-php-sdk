
# Et Fs Sector Exposure

*This model accepts additional fields of type array.*

## Structure

`EtFsSectorExposure`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `symbol` | `?string` | Optional | ETF symbol. | getSymbol(): ?string | setSymbol(?string symbol): void |
| `sectorExposure` | [`?(EtfSectorExposureData[])`](../../doc/models/etf-sector-exposure-data.md) | Optional | Array of industries and exposure levels. | getSectorExposure(): ?array | setSectorExposure(?array sectorExposure): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\EtFsSectorExposureBuilder;
use FinnhubApiLib\Models\Builders\EtfSectorExposureDataBuilder;
use FinnhubApiLib\ApiHelper;

$etFsSectorExposure = EtFsSectorExposureBuilder::init()
    ->symbol('symbol4')
    ->sectorExposure(
        [
            EtfSectorExposureDataBuilder::init()
                ->industry('industry8')
                ->exposure(22.48)
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            EtfSectorExposureDataBuilder::init()
                ->industry('industry8')
                ->exposure(22.48)
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            EtfSectorExposureDataBuilder::init()
                ->industry('industry8')
                ->exposure(22.48)
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

