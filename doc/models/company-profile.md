
# Company Profile

*This model accepts additional fields of type array.*

## Structure

`CompanyProfile`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `alias` | `?(string[])` | Optional | Company name alias. | getAlias(): ?array | setAlias(?array alias): void |
| `address` | `?string` | Optional | Address of company's headquarter. | getAddress(): ?string | setAddress(?string address): void |
| `city` | `?string` | Optional | City of company's headquarter. | getCity(): ?string | setCity(?string city): void |
| `country` | `?string` | Optional | Country of company's headquarter. | getCountry(): ?string | setCountry(?string country): void |
| `currency` | `?string` | Optional | Currency used in company filings and financials. | getCurrency(): ?string | setCurrency(?string currency): void |
| `estimateCurrency` | `?string` | Optional | Currency used in Estimates data. | getEstimateCurrency(): ?string | setEstimateCurrency(?string estimateCurrency): void |
| `marketCapCurrency` | `?string` | Optional | Currency used in market capitalization. | getMarketCapCurrency(): ?string | setMarketCapCurrency(?string marketCapCurrency): void |
| `cusip` | `?string` | Optional | CUSIP number. | getCusip(): ?string | setCusip(?string cusip): void |
| `sedol` | `?string` | Optional | Sedol number. | getSedol(): ?string | setSedol(?string sedol): void |
| `description` | `?string` | Optional | Company business summary. | getDescription(): ?string | setDescription(?string description): void |
| `exchange` | `?string` | Optional | Listed exchange. | getExchange(): ?string | setExchange(?string exchange): void |
| `ggroup` | `?string` | Optional | Industry group. | getGgroup(): ?string | setGgroup(?string ggroup): void |
| `gind` | `?string` | Optional | Industry. | getGind(): ?string | setGind(?string gind): void |
| `gsector` | `?string` | Optional | Sector. | getGsector(): ?string | setGsector(?string gsector): void |
| `gsubind` | `?string` | Optional | Sub-industry. | getGsubind(): ?string | setGsubind(?string gsubind): void |
| `isin` | `?string` | Optional | ISIN number. | getIsin(): ?string | setIsin(?string isin): void |
| `lei` | `?string` | Optional | LEI number. | getLei(): ?string | setLei(?string lei): void |
| `irUrl` | `?string` | Optional | Investor relations website. | getIrUrl(): ?string | setIrUrl(?string irUrl): void |
| `naicsNationalIndustry` | `?string` | Optional | NAICS national industry. | getNaicsNationalIndustry(): ?string | setNaicsNationalIndustry(?string naicsNationalIndustry): void |
| `naics` | `?string` | Optional | NAICS industry. | getNaics(): ?string | setNaics(?string naics): void |
| `naicsSector` | `?string` | Optional | NAICS sector. | getNaicsSector(): ?string | setNaicsSector(?string naicsSector): void |
| `naicsSubsector` | `?string` | Optional | NAICS subsector. | getNaicsSubsector(): ?string | setNaicsSubsector(?string naicsSubsector): void |
| `name` | `?string` | Optional | Company name. | getName(): ?string | setName(?string name): void |
| `phone` | `?string` | Optional | Company phone number. | getPhone(): ?string | setPhone(?string phone): void |
| `state` | `?string` | Optional | State of company's headquarter. | getState(): ?string | setState(?string state): void |
| `ticker` | `?string` | Optional | Company symbol/ticker as used on the listed exchange. | getTicker(): ?string | setTicker(?string ticker): void |
| `weburl` | `?string` | Optional | Company website. | getWeburl(): ?string | setWeburl(?string weburl): void |
| `ipo` | `?DateTime` | Optional | IPO date. | getIpo(): ?\DateTime | setIpo(?\DateTime ipo): void |
| `marketCapitalization` | `?float` | Optional | Market Capitalization. | getMarketCapitalization(): ?float | setMarketCapitalization(?float marketCapitalization): void |
| `shareOutstanding` | `?float` | Optional | Number of oustanding shares. | getShareOutstanding(): ?float | setShareOutstanding(?float shareOutstanding): void |
| `employeeTotal` | `?float` | Optional | Number of employee. | getEmployeeTotal(): ?float | setEmployeeTotal(?float employeeTotal): void |
| `logo` | `?string` | Optional | Logo image. | getLogo(): ?string | setLogo(?string logo): void |
| `finnhubIndustry` | `?string` | Optional | Finnhub industry classification. | getFinnhubIndustry(): ?string | setFinnhubIndustry(?string finnhubIndustry): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\CompanyProfileBuilder;
use FinnhubApiLib\ApiHelper;

$companyProfile = CompanyProfileBuilder::init()
    ->alias(
        [
            'alias4',
            'alias5',
            'alias6'
        ]
    )
    ->address('address2')
    ->city('city6')
    ->country('country0')
    ->currency('currency6')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

