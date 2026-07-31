
# Upgrade Downgrade

*This model accepts additional fields of type array.*

## Structure

`UpgradeDowngrade`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `symbol` | `?string` | Optional | Company symbol. | getSymbol(): ?string | setSymbol(?string symbol): void |
| `gradeTime` | `?int` | Optional | Upgrade/downgrade time in UNIX timestamp. | getGradeTime(): ?int | setGradeTime(?int gradeTime): void |
| `fromGrade` | `?string` | Optional | From grade. | getFromGrade(): ?string | setFromGrade(?string fromGrade): void |
| `toGrade` | `?string` | Optional | To grade. | getToGrade(): ?string | setToGrade(?string toGrade): void |
| `company` | `?string` | Optional | Company/analyst who did the upgrade/downgrade. | getCompany(): ?string | setCompany(?string company): void |
| `action` | `?string` | Optional | Action can take any of the following values: <code>up(upgrade), down(downgrade), main(maintains), init(initiate), reit(reiterate)</code>. | getAction(): ?string | setAction(?string action): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\UpgradeDowngradeBuilder;
use FinnhubApiLib\ApiHelper;

$upgradeDowngrade = UpgradeDowngradeBuilder::init()
    ->symbol('symbol6')
    ->gradeTime(174)
    ->fromGrade('fromGrade4')
    ->toGrade('toGrade0')
    ->company('company8')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

