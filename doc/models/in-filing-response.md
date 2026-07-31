
# In Filing Response

*This model accepts additional fields of type array.*

## Structure

`InFilingResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `filingId` | `?string` | Optional | Filing Id in Alpharesearch platform | getFilingId(): ?string | setFilingId(?string filingId): void |
| `title` | `?string` | Optional | Filing title | getTitle(): ?string | setTitle(?string title): void |
| `filerId` | `?string` | Optional | Id of the entity submitted the filing | getFilerId(): ?string | setFilerId(?string filerId): void |
| `symbol` | `?array` | Optional | List of symbol associate with this filing | getSymbol(): ?array | setSymbol(?array symbol): void |
| `name` | `?string` | Optional | Filer name | getName(): ?string | setName(?string name): void |
| `acceptanceDate` | `?string` | Optional | Date the filing is submitted. | getAcceptanceDate(): ?string | setAcceptanceDate(?string acceptanceDate): void |
| `filedDate` | `?string` | Optional | Date the filing is make available to the public | getFiledDate(): ?string | setFiledDate(?string filedDate): void |
| `reportDate` | `?string` | Optional | Date as which the filing is reported | getReportDate(): ?string | setReportDate(?string reportDate): void |
| `form` | `?string` | Optional | Filing Form | getForm(): ?string | setForm(?string form): void |
| `amend` | `?bool` | Optional | Amendment | getAmend(): ?bool | setAmend(?bool amend): void |
| `source` | `?string` | Optional | Filing Source | getSource(): ?string | setSource(?string source): void |
| `pageCount` | `?int` | Optional | Estimate number of page when printing | getPageCount(): ?int | setPageCount(?int pageCount): void |
| `documentCount` | `?int` | Optional | Number of document in this filing | getDocumentCount(): ?int | setDocumentCount(?int documentCount): void |
| `documents` | [`?(DocumentResponse[])`](../../doc/models/document-response.md) | Optional | Document for this filing. | getDocuments(): ?array | setDocuments(?array documents): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\InFilingResponseBuilder;
use FinnhubApiLib\ApiHelper;

$inFilingResponse = InFilingResponseBuilder::init()
    ->filingId('filingId6')
    ->title('title6')
    ->filerId('filerId4')
    ->symbol(ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->name('name0')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

