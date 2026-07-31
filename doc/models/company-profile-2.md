
# Company Profile 2

*This model accepts additional fields of type array.*

## Structure

`CompanyProfile2`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `country` | `?string` | Optional | Country of company's headquarter. | getCountry(): ?string | setCountry(?string country): void |
| `currency` | `?string` | Optional | Currency used in company filings. | getCurrency(): ?string | setCurrency(?string currency): void |
| `exchange` | `?string` | Optional | Listed exchange. | getExchange(): ?string | setExchange(?string exchange): void |
| `name` | `?string` | Optional | Company name. | getName(): ?string | setName(?string name): void |
| `ticker` | `?string` | Optional | Company symbol/ticker as used on the listed exchange. | getTicker(): ?string | setTicker(?string ticker): void |
| `ipo` | `?DateTime` | Optional | IPO date. | getIpo(): ?\DateTime | setIpo(?\DateTime ipo): void |
| `marketCapitalization` | `?float` | Optional | Market Capitalization. | getMarketCapitalization(): ?float | setMarketCapitalization(?float marketCapitalization): void |
| `shareOutstanding` | `?float` | Optional | Number of oustanding shares. | getShareOutstanding(): ?float | setShareOutstanding(?float shareOutstanding): void |
| `logo` | `?string` | Optional | Logo image. | getLogo(): ?string | setLogo(?string logo): void |
| `phone` | `?string` | Optional | Company phone number. | getPhone(): ?string | setPhone(?string phone): void |
| `weburl` | `?string` | Optional | Company website. | getWeburl(): ?string | setWeburl(?string weburl): void |
| `finnhubIndustry` | `?string` | Optional | Finnhub industry classification. | getFinnhubIndustry(): ?string | setFinnhubIndustry(?string finnhubIndustry): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\CompanyProfile2Builder;
use FinnhubApiLib\ApiHelper;

$companyProfile2 = CompanyProfile2Builder::init()
    ->country('country4')
    ->currency('currency0')
    ->exchange('exchange4')
    ->name('name0')
    ->ticker('ticker2')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

