
# Search Body

*This model accepts additional fields of type array.*

## Structure

`SearchBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `query` | `string` | Required | Search query | getQuery(): string | setQuery(string query): void |
| `isins` | `?string` | Optional | List of isin to search, comma separated (Max: 50). | getIsins(): ?string | setIsins(?string isins): void |
| `cusips` | `?string` | Optional | List of cusip to search, comma separated (Max: 50). | getCusips(): ?string | setCusips(?string cusips): void |
| `ciks` | `?string` | Optional | List of SEC Center Index Key to search, comma separated (Max: 50). | getCiks(): ?string | setCiks(?string ciks): void |
| `sedarIds` | `?string` | Optional | List of SEDAR issuer number to search, comma separated (Max: 50). | getSedarIds(): ?string | setSedarIds(?string sedarIds): void |
| `chIds` | `?string` | Optional | List of Companies House number to search, comma separated (Max: 50). | getChIds(): ?string | setChIds(?string chIds): void |
| `symbols` | `?string` | Optional | List of symbols to search, comma separated (Max: 50). | getSymbols(): ?string | setSymbols(?string symbols): void |
| `sedols` | `?string` | Optional | List of sedols to search, comma separated (Max: 50). | getSedols(): ?string | setSedols(?string sedols): void |
| `sources` | `?string` | Optional | List of sources to search, comma separated (Max: 50). Look at <code>/filter</code> endpoint to see all available values. | getSources(): ?string | setSources(?string sources): void |
| `forms` | `?string` | Optional | List of forms to search, comma separated (Max: 50). Look at <code>/filter</code> endpoint to see all available values. | getForms(): ?string | setForms(?string forms): void |
| `gics` | `?string` | Optional | List of gics to search, comma separated (Max: 50). Look at <code>/filter</code> endpoint to see all available values. | getGics(): ?string | setGics(?string gics): void |
| `naics` | `?string` | Optional | List of sources to search, comma separated (Max: 50). Look at <code>/filter</code> endpoint to see all available values. | getNaics(): ?string | setNaics(?string naics): void |
| `exhibits` | `?string` | Optional | List of exhibits to search, comma separated (Max: 50). Look at <code>/filter</code> endpoint to see all available values. | getExhibits(): ?string | setExhibits(?string exhibits): void |
| `exchanges` | `?string` | Optional | List of exchanges to search, comma separated (Max: 50). Look at <code>/filter</code> endpoint to see all available values. | getExchanges(): ?string | setExchanges(?string exchanges): void |
| `countries` | `?string` | Optional | List of sources to search, comma separated (Max: 50). Look at <code>/filter</code> endpoint to see all available values. | getCountries(): ?string | setCountries(?string countries): void |
| `acts` | `?string` | Optional | List of SEC's exchanges act to search, comma separated. Look at <code>/filter</code> endpoint to see all available values. | getActs(): ?string | setActs(?string acts): void |
| `caps` | `?string` | Optional | List of market capitalization to search, comma separated. Look at <code>/filter</code> endpoint to see all available values. | getCaps(): ?string | setCaps(?string caps): void |
| `fromDate` | `?string` | Optional | Search from date in format: YYYY-MM-DD, default from the last 2 years | getFromDate(): ?string | setFromDate(?string fromDate): void |
| `toDate` | `?string` | Optional | Search to date in format: YYYY-MM-DD, default to today | getToDate(): ?string | setToDate(?string toDate): void |
| `page` | `?string` | Optional | Use for pagination, default to page 1 | getPage(): ?string | setPage(?string page): void |
| `sort` | `?string` | Optional | Sort result by, default: sortMostRecent. Look at <code>/filter</code> endpoint to see all available values. | getSort(): ?string | setSort(?string sort): void |
| `highlighted` | `?bool` | Optional | Enable highlight in returned filings. If enabled, only return 10 results each time | getHighlighted(): ?bool | setHighlighted(?bool highlighted): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\SearchBodyBuilder;
use FinnhubApiLib\ApiHelper;

$searchBody = SearchBodyBuilder::init(
    'query8'
)
    ->isins('isins6')
    ->cusips('cusips2')
    ->ciks('ciks0')
    ->sedarIds('sedarIds4')
    ->chIds('chIds8')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

