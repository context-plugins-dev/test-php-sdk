
# Country Metadata

*This model accepts additional fields of type array.*

## Structure

`CountryMetadata`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `country` | `?string` | Optional | Country name | getCountry(): ?string | setCountry(?string country): void |
| `code2` | `?string` | Optional | Alpha 2 code | getCode2(): ?string | setCode2(?string code2): void |
| `code3` | `?string` | Optional | Alpha 3 code | getCode3(): ?string | setCode3(?string code3): void |
| `codeNo` | `?string` | Optional | UN code | getCodeNo(): ?string | setCodeNo(?string codeNo): void |
| `currency` | `?string` | Optional | Currency name | getCurrency(): ?string | setCurrency(?string currency): void |
| `currencyCode` | `?string` | Optional | Currency code | getCurrencyCode(): ?string | setCurrencyCode(?string currencyCode): void |
| `region` | `?string` | Optional | Region | getRegion(): ?string | setRegion(?string region): void |
| `subRegion` | `?string` | Optional | Sub-Region | getSubRegion(): ?string | setSubRegion(?string subRegion): void |
| `rating` | `?string` | Optional | Moody's credit risk rating. | getRating(): ?string | setRating(?string rating): void |
| `defaultSpread` | `?float` | Optional | Default spread | getDefaultSpread(): ?float | setDefaultSpread(?float defaultSpread): void |
| `countryRiskPremium` | `?float` | Optional | Country risk premium | getCountryRiskPremium(): ?float | setCountryRiskPremium(?float countryRiskPremium): void |
| `equityRiskPremium` | `?float` | Optional | Equity risk premium | getEquityRiskPremium(): ?float | setEquityRiskPremium(?float equityRiskPremium): void |
| `logo` | `?string` | Optional | Flag image | getLogo(): ?string | setLogo(?string logo): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\CountryMetadataBuilder;
use FinnhubApiLib\ApiHelper;

$countryMetadata = CountryMetadataBuilder::init()
    ->country('country0')
    ->code2('code28')
    ->code3('code36')
    ->codeNo('codeNo8')
    ->currency('currency6')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

