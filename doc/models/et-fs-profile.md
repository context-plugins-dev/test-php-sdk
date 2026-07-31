
# Et Fs Profile

*This model accepts additional fields of type array.*

## Structure

`EtFsProfile`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `symbol` | `?string` | Optional | Symbol. | getSymbol(): ?string | setSymbol(?string symbol): void |
| `profile` | [`?EtfProfileData`](../../doc/models/etf-profile-data.md) | Optional | - | getProfile(): ?EtfProfileData | setProfile(?EtfProfileData profile): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\EtFsProfileBuilder;
use FinnhubApiLib\Models\Builders\EtfProfileDataBuilder;
use FinnhubApiLib\ApiHelper;

$etFsProfile = EtFsProfileBuilder::init()
    ->symbol('symbol4')
    ->profile(
        EtfProfileDataBuilder::init()
            ->name('name0')
            ->assetClass('assetClass2')
            ->investmentSegment('investmentSegment2')
            ->aum(206.54)
            ->nav(6.92)
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

