
# Company News

*This model accepts additional fields of type array.*

## Structure

`CompanyNews`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `category` | `?string` | Optional | News category. | getCategory(): ?string | setCategory(?string category): void |
| `datetime` | `?int` | Optional | Published time in UNIX timestamp. | getDatetime(): ?int | setDatetime(?int datetime): void |
| `headline` | `?string` | Optional | News headline. | getHeadline(): ?string | setHeadline(?string headline): void |
| `id` | `?int` | Optional | News ID. This value can be used for <code>minId</code> params to get the latest news only. | getId(): ?int | setId(?int id): void |
| `image` | `?string` | Optional | Thumbnail image URL. | getImage(): ?string | setImage(?string image): void |
| `related` | `?string` | Optional | Related stocks and companies mentioned in the article. | getRelated(): ?string | setRelated(?string related): void |
| `source` | `?string` | Optional | News source. | getSource(): ?string | setSource(?string source): void |
| `summary` | `?string` | Optional | News summary. | getSummary(): ?string | setSummary(?string summary): void |
| `url` | `?string` | Optional | URL of the original article. | getUrl(): ?string | setUrl(?string url): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\CompanyNewsBuilder;
use FinnhubApiLib\ApiHelper;

$companyNews = CompanyNewsBuilder::init()
    ->category('category0')
    ->datetime(166)
    ->headline('headline8')
    ->id(88)
    ->image('image4')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

