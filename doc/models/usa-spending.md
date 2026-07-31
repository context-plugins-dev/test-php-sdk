
# Usa Spending

*This model accepts additional fields of type array.*

## Structure

`UsaSpending`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `symbol` | `?string` | Optional | Symbol. | getSymbol(): ?string | setSymbol(?string symbol): void |
| `recipientName` | `?string` | Optional | Company's name. | getRecipientName(): ?string | setRecipientName(?string recipientName): void |
| `recipientParentName` | `?string` | Optional | Company's name. | getRecipientParentName(): ?string | setRecipientParentName(?string recipientParentName): void |
| `awardDescription` | `?string` | Optional | Description. | getAwardDescription(): ?string | setAwardDescription(?string awardDescription): void |
| `country` | `?string` | Optional | Recipient's country. | getCountry(): ?string | setCountry(?string country): void |
| `actionDate` | `?string` | Optional | Period. | getActionDate(): ?string | setActionDate(?string actionDate): void |
| `totalValue` | `?float` | Optional | Income reported by lobbying firms. | getTotalValue(): ?float | setTotalValue(?float totalValue): void |
| `performanceStartDate` | `?string` | Optional | Performance start date. | getPerformanceStartDate(): ?string | setPerformanceStartDate(?string performanceStartDate): void |
| `performanceEndDate` | `?string` | Optional | Performance end date. | getPerformanceEndDate(): ?string | setPerformanceEndDate(?string performanceEndDate): void |
| `awardingAgencyName` | `?string` | Optional | Award agency. | getAwardingAgencyName(): ?string | setAwardingAgencyName(?string awardingAgencyName): void |
| `awardingSubAgencyName` | `?string` | Optional | Award sub-agency. | getAwardingSubAgencyName(): ?string | setAwardingSubAgencyName(?string awardingSubAgencyName): void |
| `awardingOfficeName` | `?string` | Optional | Award office name. | getAwardingOfficeName(): ?string | setAwardingOfficeName(?string awardingOfficeName): void |
| `performanceCountry` | `?string` | Optional | Performance country. | getPerformanceCountry(): ?string | setPerformanceCountry(?string performanceCountry): void |
| `performanceCity` | `?string` | Optional | Performance city. | getPerformanceCity(): ?string | setPerformanceCity(?string performanceCity): void |
| `performanceCounty` | `?string` | Optional | Performance county. | getPerformanceCounty(): ?string | setPerformanceCounty(?string performanceCounty): void |
| `performanceState` | `?string` | Optional | Performance state. | getPerformanceState(): ?string | setPerformanceState(?string performanceState): void |
| `performanceZipCode` | `?string` | Optional | Performance zip code. | getPerformanceZipCode(): ?string | setPerformanceZipCode(?string performanceZipCode): void |
| `performanceCongressionalDistrict` | `?string` | Optional | Performance congressional district. | getPerformanceCongressionalDistrict(): ?string | setPerformanceCongressionalDistrict(?string performanceCongressionalDistrict): void |
| `naicsCode` | `?string` | Optional | NAICS code. | getNaicsCode(): ?string | setNaicsCode(?string naicsCode): void |
| `permalink` | `?string` | Optional | Permalink. | getPermalink(): ?string | setPermalink(?string permalink): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\UsaSpendingBuilder;
use FinnhubApiLib\ApiHelper;

$usaSpending = UsaSpendingBuilder::init()
    ->symbol('symbol2')
    ->recipientName('recipientName0')
    ->recipientParentName('recipientParentName8')
    ->awardDescription('awardDescription4')
    ->country('country0')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

