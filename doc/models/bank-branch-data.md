
# Bank Branch Data

*This model accepts additional fields of type array.*

## Structure

`BankBranchData`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `branchId` | `?string` | Optional | Branch ID | getBranchId(): ?string | setBranchId(?string branchId): void |
| `address` | `?string` | Optional | Branch address | getAddress(): ?string | setAddress(?string address): void |
| `state` | `?string` | Optional | State | getState(): ?string | setState(?string state): void |
| `zipCode` | `?string` | Optional | Zip code | getZipCode(): ?string | setZipCode(?string zipCode): void |
| `date` | `?string` | Optional | Date opened | getDate(): ?string | setDate(?string date): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\BankBranchDataBuilder;
use FinnhubApiLib\ApiHelper;

$bankBranchData = BankBranchDataBuilder::init()
    ->branchId('branchId8')
    ->address('address2')
    ->state('state2')
    ->zipCode('zipCode8')
    ->date('date2')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

