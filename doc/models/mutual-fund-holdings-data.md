
# Mutual Fund Holdings Data

*This model accepts additional fields of type array.*

## Structure

`MutualFundHoldingsData`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `symbol` | `?string` | Optional | Symbol description | getSymbol(): ?string | setSymbol(?string symbol): void |
| `name` | `?string` | Optional | Security name | getName(): ?string | setName(?string name): void |
| `isin` | `?string` | Optional | ISIN. | getIsin(): ?string | setIsin(?string isin): void |
| `cusip` | `?string` | Optional | CUSIP. | getCusip(): ?string | setCusip(?string cusip): void |
| `share` | `?float` | Optional | Number of shares. | getShare(): ?float | setShare(?float share): void |
| `percent` | `?float` | Optional | Portfolio's percent | getPercent(): ?float | setPercent(?float percent): void |
| `value` | `?float` | Optional | Market value | getValue(): ?float | setValue(?float value): void |
| `assetType` | `?string` | Optional | Asset type. Can be 1 of the following values: <code>Equity</code>, <code>ETP</code>, <code>Fund</code>, <code>Bond</code>, <code>Other</code> or empty. | getAssetType(): ?string | setAssetType(?string assetType): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\MutualFundHoldingsDataBuilder;
use FinnhubApiLib\ApiHelper;

$mutualFundHoldingsData = MutualFundHoldingsDataBuilder::init()
    ->symbol('symbol8')
    ->name('name6')
    ->isin('isin4')
    ->cusip('cusip4')
    ->share(208.36)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

