
# Institutional Portfolio Info

*This model accepts additional fields of type array.*

## Structure

`InstitutionalPortfolioInfo`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `symbol` | `?string` | Optional | Symbol. | getSymbol(): ?string | setSymbol(?string symbol): void |
| `cusip` | `?string` | Optional | CUSIP. | getCusip(): ?string | setCusip(?string cusip): void |
| `name` | `?string` | Optional | Position's name. | getName(): ?string | setName(?string name): void |
| `putCall` | `?string` | Optional | <code>put</code> or <code>call</code> for options. | getPutCall(): ?string | setPutCall(?string putCall): void |
| `change` | `?float` | Optional | Number of shares change. | getChange(): ?float | setChange(?float change): void |
| `noVoting` | `?float` | Optional | Number of shares with no voting rights. | getNoVoting(): ?float | setNoVoting(?float noVoting): void |
| `percentage` | `?float` | Optional | Percentage of portfolio. | getPercentage(): ?float | setPercentage(?float percentage): void |
| `share` | `?float` | Optional | Number of shares. | getShare(): ?float | setShare(?float share): void |
| `sharedVoting` | `?float` | Optional | Number of shares with shared voting rights. | getSharedVoting(): ?float | setSharedVoting(?float sharedVoting): void |
| `soleVoting` | `?float` | Optional | Number of shares with sole voting rights. | getSoleVoting(): ?float | setSoleVoting(?float soleVoting): void |
| `value` | `?float` | Optional | Position value. | getValue(): ?float | setValue(?float value): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\InstitutionalPortfolioInfoBuilder;
use FinnhubApiLib\ApiHelper;

$institutionalPortfolioInfo = InstitutionalPortfolioInfoBuilder::init()
    ->symbol('symbol6')
    ->cusip('cusip0')
    ->name('name2')
    ->putCall('putCall2')
    ->change(60.96)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

