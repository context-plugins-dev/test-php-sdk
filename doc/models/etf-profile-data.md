
# Etf Profile Data

*This model accepts additional fields of type array.*

## Structure

`EtfProfileData`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `name` | `?string` | Optional | Name | getName(): ?string | setName(?string name): void |
| `assetClass` | `?string` | Optional | Asset Class. | getAssetClass(): ?string | setAssetClass(?string assetClass): void |
| `investmentSegment` | `?string` | Optional | Investment Segment. | getInvestmentSegment(): ?string | setInvestmentSegment(?string investmentSegment): void |
| `aum` | `?float` | Optional | AUM. | getAum(): ?float | setAum(?float aum): void |
| `nav` | `?float` | Optional | NAV. | getNav(): ?float | setNav(?float nav): void |
| `navCurrency` | `?string` | Optional | NAV currency. | getNavCurrency(): ?string | setNavCurrency(?string navCurrency): void |
| `expenseRatio` | `?float` | Optional | Expense ratio. For non-US funds, this is the <a href="https://www.esma.europa.eu/sites/default/files/library/2015/11/09_1028_final_kid_ongoing_charges_methodology_for_publication_u_2_.pdf" target="_blank">KID ongoing charges<a/>. | getExpenseRatio(): ?float | setExpenseRatio(?float expenseRatio): void |
| `trackingIndex` | `?string` | Optional | Tracking Index. | getTrackingIndex(): ?string | setTrackingIndex(?string trackingIndex): void |
| `etfCompany` | `?string` | Optional | ETF issuer. | getEtfCompany(): ?string | setEtfCompany(?string etfCompany): void |
| `domicile` | `?string` | Optional | ETF domicile. | getDomicile(): ?string | setDomicile(?string domicile): void |
| `inceptionDate` | `?DateTime` | Optional | Inception date. | getInceptionDate(): ?\DateTime | setInceptionDate(?\DateTime inceptionDate): void |
| `website` | `?string` | Optional | ETF's website. | getWebsite(): ?string | setWebsite(?string website): void |
| `logo` | `?string` | Optional | Logo. | getLogo(): ?string | setLogo(?string logo): void |
| `isin` | `?string` | Optional | ISIN. | getIsin(): ?string | setIsin(?string isin): void |
| `cusip` | `?string` | Optional | CUSIP. | getCusip(): ?string | setCusip(?string cusip): void |
| `priceToEarnings` | `?float` | Optional | P/E. | getPriceToEarnings(): ?float | setPriceToEarnings(?float priceToEarnings): void |
| `priceToBook` | `?float` | Optional | P/B. | getPriceToBook(): ?float | setPriceToBook(?float priceToBook): void |
| `avgVolume` | `?float` | Optional | 30-day average volume. | getAvgVolume(): ?float | setAvgVolume(?float avgVolume): void |
| `description` | `?string` | Optional | ETF's description. | getDescription(): ?string | setDescription(?string description): void |
| `isInverse` | `?bool` | Optional | Whether the ETF is inverse | getIsInverse(): ?bool | setIsInverse(?bool isInverse): void |
| `isLeveraged` | `?bool` | Optional | Whether the ETF is leveraged | getIsLeveraged(): ?bool | setIsLeveraged(?bool isLeveraged): void |
| `leverageFactor` | `?float` | Optional | Leverage factor. | getLeverageFactor(): ?float | setLeverageFactor(?float leverageFactor): void |
| `dividendYield` | `?float` | Optional | Dividend yield. | getDividendYield(): ?float | setDividendYield(?float dividendYield): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\EtfProfileDataBuilder;
use FinnhubApiLib\ApiHelper;

$etfProfileData = EtfProfileDataBuilder::init()
    ->name('name6')
    ->assetClass('assetClass8')
    ->investmentSegment('investmentSegment8')
    ->aum(225.7)
    ->nav(26.08)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

