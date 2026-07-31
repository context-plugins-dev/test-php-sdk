
# Filing

*This model accepts additional fields of type array.*

## Structure

`Filing`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `accessNumber` | `?string` | Optional | Access number. | getAccessNumber(): ?string | setAccessNumber(?string accessNumber): void |
| `symbol` | `?string` | Optional | Symbol. | getSymbol(): ?string | setSymbol(?string symbol): void |
| `cik` | `?string` | Optional | CIK. | getCik(): ?string | setCik(?string cik): void |
| `form` | `?string` | Optional | Form type. | getForm(): ?string | setForm(?string form): void |
| `filedDate` | `?string` | Optional | Filed date <code>%Y-%m-%d %H:%M:%S</code>. | getFiledDate(): ?string | setFiledDate(?string filedDate): void |
| `acceptedDate` | `?string` | Optional | Accepted date <code>%Y-%m-%d %H:%M:%S</code>. | getAcceptedDate(): ?string | setAcceptedDate(?string acceptedDate): void |
| `reportUrl` | `?string` | Optional | Report's URL. | getReportUrl(): ?string | setReportUrl(?string reportUrl): void |
| `filingUrl` | `?string` | Optional | Filing's URL. | getFilingUrl(): ?string | setFilingUrl(?string filingUrl): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\FilingBuilder;
use FinnhubApiLib\ApiHelper;

$filing = FilingBuilder::init()
    ->accessNumber('accessNumber0')
    ->symbol('symbol4')
    ->cik('cik6')
    ->form('form2')
    ->filedDate('filedDate4')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

