
# Employee Count

*This model accepts additional fields of type array.*

## Structure

`EmployeeCount`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `atDate` | `?string` | Optional | Date of the reading | getAtDate(): ?string | setAtDate(?string atDate): void |
| `employee` | `?float` | Optional | Value | getEmployee(): ?float | setEmployee(?float employee): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\EmployeeCountBuilder;
use FinnhubApiLib\ApiHelper;

$employeeCount = EmployeeCountBuilder::init()
    ->atDate('atDate2')
    ->employee(229.24)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

