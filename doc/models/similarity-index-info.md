
# Similarity Index Info

*This model accepts additional fields of type array.*

## Structure

`SimilarityIndexInfo`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `cik` | `?string` | Optional | CIK. | getCik(): ?string | setCik(?string cik): void |
| `item1` | `?float` | Optional | Cosine similarity of Item 1 (Business). This number is only available for Annual reports. | getItem1(): ?float | setItem1(?float item1): void |
| `item1A` | `?float` | Optional | Cosine similarity of Item 1A (Risk Factors). This number is available for both Annual and Quarterly reports. | getItem1A(): ?float | setItem1A(?float item1A): void |
| `item2` | `?float` | Optional | Cosine similarity of Item 2 (Management’s Discussion and Analysis of Financial Condition and Results of Operations). This number is only available for Quarterly reports. | getItem2(): ?float | setItem2(?float item2): void |
| `item7` | `?float` | Optional | Cosine similarity of Item 7 (Management’s Discussion and Analysis of Financial Condition and Results of Operations). This number is only available for Annual reports. | getItem7(): ?float | setItem7(?float item7): void |
| `item7A` | `?float` | Optional | Cosine similarity of Item 7A (Quantitative and Qualitative Disclosures About Market Risk). This number is only available for Annual reports. | getItem7A(): ?float | setItem7A(?float item7A): void |
| `accessNumber` | `?string` | Optional | Access number. | getAccessNumber(): ?string | setAccessNumber(?string accessNumber): void |
| `form` | `?string` | Optional | Form type. | getForm(): ?string | setForm(?string form): void |
| `filedDate` | `?string` | Optional | Filed date <code>%Y-%m-%d %H:%M:%S</code>. | getFiledDate(): ?string | setFiledDate(?string filedDate): void |
| `acceptedDate` | `?string` | Optional | Accepted date <code>%Y-%m-%d %H:%M:%S</code>. | getAcceptedDate(): ?string | setAcceptedDate(?string acceptedDate): void |
| `reportUrl` | `?string` | Optional | Report's URL. | getReportUrl(): ?string | setReportUrl(?string reportUrl): void |
| `filingUrl` | `?string` | Optional | Filing's URL. | getFilingUrl(): ?string | setFilingUrl(?string filingUrl): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\SimilarityIndexInfoBuilder;
use FinnhubApiLib\ApiHelper;

$similarityIndexInfo = SimilarityIndexInfoBuilder::init()
    ->cik('cik6')
    ->item1(90.12)
    ->item1A(25.06)
    ->item2(193.26)
    ->item7(94.86)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

