
# Mutual Fund Profile

*This model accepts additional fields of type array.*

## Structure

`MutualFundProfile`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `symbol` | `?string` | Optional | Symbol. | getSymbol(): ?string | setSymbol(?string symbol): void |
| `profile` | [`?MutualFundProfileData`](../../doc/models/mutual-fund-profile-data.md) | Optional | - | getProfile(): ?MutualFundProfileData | setProfile(?MutualFundProfileData profile): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\MutualFundProfileBuilder;
use FinnhubApiLib\Models\Builders\MutualFundProfileDataBuilder;
use FinnhubApiLib\ApiHelper;

$mutualFundProfile = MutualFundProfileBuilder::init()
    ->symbol('symbol0')
    ->profile(
        MutualFundProfileDataBuilder::init()
            ->name('name0')
            ->category('category8')
            ->investmentSegment('investmentSegment2')
            ->totalNav(44.98)
            ->expenseRatio(82.2)
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

