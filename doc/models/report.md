
# Report

*This model accepts additional fields of type array.*

## Structure

`Report`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `accessNumber` | `?string` | Optional | Access number. | getAccessNumber(): ?string | setAccessNumber(?string accessNumber): void |
| `symbol` | `?string` | Optional | Symbol. | getSymbol(): ?string | setSymbol(?string symbol): void |
| `cik` | `?string` | Optional | CIK. | getCik(): ?string | setCik(?string cik): void |
| `year` | `?int` | Optional | Year. | getYear(): ?int | setYear(?int year): void |
| `quarter` | `?int` | Optional | Quarter. | getQuarter(): ?int | setQuarter(?int quarter): void |
| `form` | `?string` | Optional | Form type. | getForm(): ?string | setForm(?string form): void |
| `startDate` | `?string` | Optional | Period start date <code>%Y-%m-%d %H:%M:%S</code>. | getStartDate(): ?string | setStartDate(?string startDate): void |
| `endDate` | `?string` | Optional | Period end date <code>%Y-%m-%d %H:%M:%S</code>. | getEndDate(): ?string | setEndDate(?string endDate): void |
| `filedDate` | `?string` | Optional | Filed date <code>%Y-%m-%d %H:%M:%S</code>. | getFiledDate(): ?string | setFiledDate(?string filedDate): void |
| `acceptedDate` | `?string` | Optional | Accepted date <code>%Y-%m-%d %H:%M:%S</code>. | getAcceptedDate(): ?string | setAcceptedDate(?string acceptedDate): void |
| `report` | `?array` | Optional | - | getReport(): ?array | setReport(?array report): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\ReportBuilder;
use FinnhubApiLib\ApiHelper;

$report = ReportBuilder::init()
    ->accessNumber('accessNumber0')
    ->symbol('symbol6')
    ->cik('cik6')
    ->year(54)
    ->quarter(134)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

