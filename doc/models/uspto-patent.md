
# Uspto Patent

*This model accepts additional fields of type array.*

## Structure

`UsptoPatent`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `applicationNumber` | `?string` | Optional | Application Number. | getApplicationNumber(): ?string | setApplicationNumber(?string applicationNumber): void |
| `companyFilingName` | `?(string[])` | Optional | Array of companies' name on the patent. | getCompanyFilingName(): ?array | setCompanyFilingName(?array companyFilingName): void |
| `filingDate` | `?string` | Optional | Filing date. | getFilingDate(): ?string | setFilingDate(?string filingDate): void |
| `description` | `?string` | Optional | Description. | getDescription(): ?string | setDescription(?string description): void |
| `filingStatus` | `?string` | Optional | Filing status. | getFilingStatus(): ?string | setFilingStatus(?string filingStatus): void |
| `patentNumber` | `?string` | Optional | Patent number. | getPatentNumber(): ?string | setPatentNumber(?string patentNumber): void |
| `publicationDate` | `?string` | Optional | Publication date. | getPublicationDate(): ?string | setPublicationDate(?string publicationDate): void |
| `patentType` | `?string` | Optional | Patent's type. | getPatentType(): ?string | setPatentType(?string patentType): void |
| `url` | `?string` | Optional | URL of the original article. | getUrl(): ?string | setUrl(?string url): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\UsptoPatentBuilder;
use FinnhubApiLib\ApiHelper;

$usptoPatent = UsptoPatentBuilder::init()
    ->applicationNumber('applicationNumber2')
    ->companyFilingName(
        [
            'companyFilingName5'
        ]
    )
    ->filingDate('filingDate4')
    ->description('description8')
    ->filingStatus('filingStatus4')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

