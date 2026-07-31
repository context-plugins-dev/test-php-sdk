
# Institutional Profile

*This model accepts additional fields of type array.*

## Structure

`InstitutionalProfile`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `cik` | `?string` | Optional | CIK. | getCik(): ?string | setCik(?string cik): void |
| `data` | [`?(InstitutionalProfileInfo[])`](../../doc/models/institutional-profile-info.md) | Optional | Array of investors. | getData(): ?array | setData(?array data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\InstitutionalProfileBuilder;
use FinnhubApiLib\Models\Builders\InstitutionalProfileInfoBuilder;
use FinnhubApiLib\ApiHelper;

$institutionalProfile = InstitutionalProfileBuilder::init()
    ->cik('cik2')
    ->data(
        [
            InstitutionalProfileInfoBuilder::init()
                ->cik('cik2')
                ->firmType('firmType6')
                ->manager('manager2')
                ->philosophy('philosophy8')
                ->profile('profile0')
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

