
# Company

*This model accepts additional fields of type array.*

## Structure

`Company`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `name` | `?string` | Optional | Executive name | getName(): ?string | setName(?string name): void |
| `age` | `?int` | Optional | Age | getAge(): ?int | setAge(?int age): void |
| `title` | `?string` | Optional | Title | getTitle(): ?string | setTitle(?string title): void |
| `since` | `?string` | Optional | Year first appointed as executive/director of the company | getSince(): ?string | setSince(?string since): void |
| `sex` | `?string` | Optional | Sex | getSex(): ?string | setSex(?string sex): void |
| `compensation` | `?int` | Optional | Total compensation | getCompensation(): ?int | setCompensation(?int compensation): void |
| `currency` | `?string` | Optional | Compensation currency | getCurrency(): ?string | setCurrency(?string currency): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\CompanyBuilder;
use FinnhubApiLib\ApiHelper;

$company = CompanyBuilder::init()
    ->name('name0')
    ->age(212)
    ->title('title6')
    ->since('since0')
    ->sex('sex8')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

