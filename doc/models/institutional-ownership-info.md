
# Institutional Ownership Info

*This model accepts additional fields of type array.*

## Structure

`InstitutionalOwnershipInfo`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `cik` | `?string` | Optional | Investor's company CIK. | getCik(): ?string | setCik(?string cik): void |
| `name` | `?string` | Optional | Firm's name. | getName(): ?string | setName(?string name): void |
| `putCall` | `?string` | Optional | <code>put</code> or <code>call</code> for options. | getPutCall(): ?string | setPutCall(?string putCall): void |
| `change` | `?float` | Optional | Number of shares change. | getChange(): ?float | setChange(?float change): void |
| `noVoting` | `?float` | Optional | Number of shares with no voting rights. | getNoVoting(): ?float | setNoVoting(?float noVoting): void |
| `percentage` | `?float` | Optional | Percentage of portfolio. | getPercentage(): ?float | setPercentage(?float percentage): void |
| `share` | `?float` | Optional | News score. | getShare(): ?float | setShare(?float share): void |
| `sharedVoting` | `?float` | Optional | Number of shares with shared voting rights. | getSharedVoting(): ?float | setSharedVoting(?float sharedVoting): void |
| `soleVoting` | `?float` | Optional | Number of shares with sole voting rights. | getSoleVoting(): ?float | setSoleVoting(?float soleVoting): void |
| `value` | `?float` | Optional | Position value. | getValue(): ?float | setValue(?float value): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\InstitutionalOwnershipInfoBuilder;
use FinnhubApiLib\ApiHelper;

$institutionalOwnershipInfo = InstitutionalOwnershipInfoBuilder::init()
    ->cik('cik2')
    ->name('name0')
    ->putCall('putCall0')
    ->change(124.64)
    ->noVoting(239.84)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

