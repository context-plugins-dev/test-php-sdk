
# Institutional Profile Info

*This model accepts additional fields of type array.*

## Structure

`InstitutionalProfileInfo`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `cik` | `?string` | Optional | Investor's company CIK. | getCik(): ?string | setCik(?string cik): void |
| `firmType` | `?string` | Optional | Firm type. | getFirmType(): ?string | setFirmType(?string firmType): void |
| `manager` | `?string` | Optional | Manager. | getManager(): ?string | setManager(?string manager): void |
| `philosophy` | `?string` | Optional | Investing philosophy. | getPhilosophy(): ?string | setPhilosophy(?string philosophy): void |
| `profile` | `?string` | Optional | Profile info. | getProfile(): ?string | setProfile(?string profile): void |
| `profileImg` | `?string` | Optional | Profile image. | getProfileImg(): ?string | setProfileImg(?string profileImg): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\InstitutionalProfileInfoBuilder;
use FinnhubApiLib\ApiHelper;

$institutionalProfileInfo = InstitutionalProfileInfoBuilder::init()
    ->cik('cik0')
    ->firmType('firmType4')
    ->manager('manager0')
    ->philosophy('philosophy6')
    ->profile('profile2')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

