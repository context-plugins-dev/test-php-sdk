
# International Filing

*This model accepts additional fields of type array.*

## Structure

`InternationalFiling`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `symbol` | `?string` | Optional | Symbol. | getSymbol(): ?string | setSymbol(?string symbol): void |
| `companyName` | `?string` | Optional | Company name. | getCompanyName(): ?string | setCompanyName(?string companyName): void |
| `filedDate` | `?string` | Optional | Filed date <code>%Y-%m-%d %H:%M:%S</code>. | getFiledDate(): ?string | setFiledDate(?string filedDate): void |
| `category` | `?string` | Optional | Category. | getCategory(): ?string | setCategory(?string category): void |
| `title` | `?string` | Optional | Document's title. | getTitle(): ?string | setTitle(?string title): void |
| `description` | `?string` | Optional | Document's description. | getDescription(): ?string | setDescription(?string description): void |
| `url` | `?string` | Optional | Url. | getUrl(): ?string | setUrl(?string url): void |
| `language` | `?string` | Optional | Language. | getLanguage(): ?string | setLanguage(?string language): void |
| `country` | `?string` | Optional | Country. | getCountry(): ?string | setCountry(?string country): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\InternationalFilingBuilder;
use FinnhubApiLib\ApiHelper;

$internationalFiling = InternationalFilingBuilder::init()
    ->symbol('symbol2')
    ->companyName('companyName8')
    ->filedDate('filedDate6')
    ->category('category4')
    ->title('title8')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

