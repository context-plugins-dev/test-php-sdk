
# Mutual Fund Profile Data

*This model accepts additional fields of type array.*

## Structure

`MutualFundProfileData`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `name` | `?string` | Optional | Name | getName(): ?string | setName(?string name): void |
| `category` | `?string` | Optional | Fund's category. | getCategory(): ?string | setCategory(?string category): void |
| `investmentSegment` | `?string` | Optional | Investment Segment. | getInvestmentSegment(): ?string | setInvestmentSegment(?string investmentSegment): void |
| `totalNav` | `?float` | Optional | NAV. | getTotalNav(): ?float | setTotalNav(?float totalNav): void |
| `expenseRatio` | `?float` | Optional | Expense ratio. | getExpenseRatio(): ?float | setExpenseRatio(?float expenseRatio): void |
| `benchmark` | `?string` | Optional | Index benchmark. | getBenchmark(): ?string | setBenchmark(?string benchmark): void |
| `inceptionDate` | `?DateTime` | Optional | Inception date. | getInceptionDate(): ?\DateTime | setInceptionDate(?\DateTime inceptionDate): void |
| `description` | `?string` | Optional | Fund's description. | getDescription(): ?string | setDescription(?string description): void |
| `fundFamily` | `?string` | Optional | Fund Family. | getFundFamily(): ?string | setFundFamily(?string fundFamily): void |
| `fundCompany` | `?string` | Optional | Fund Company. | getFundCompany(): ?string | setFundCompany(?string fundCompany): void |
| `manager` | `?string` | Optional | Fund's managers. | getManager(): ?string | setManager(?string manager): void |
| `status` | `?string` | Optional | Status. | getStatus(): ?string | setStatus(?string status): void |
| `beta` | `?float` | Optional | Beta. | getBeta(): ?float | setBeta(?float beta): void |
| `deferredLoad` | `?float` | Optional | Deferred load. | getDeferredLoad(): ?float | setDeferredLoad(?float deferredLoad): void |
| `fee12B1` | `?float` | Optional | 12B-1 fee. | getFee12B1(): ?float | setFee12B1(?float fee12B1): void |
| `frontLoad` | `?float` | Optional | Front Load. | getFrontLoad(): ?float | setFrontLoad(?float frontLoad): void |
| `iraMinInvestment` | `?float` | Optional | IRA minimum investment. | getIraMinInvestment(): ?float | setIraMinInvestment(?float iraMinInvestment): void |
| `isin` | `?string` | Optional | ISIN. | getIsin(): ?string | setIsin(?string isin): void |
| `cusip` | `?string` | Optional | CUSIP. | getCusip(): ?string | setCusip(?string cusip): void |
| `maxRedemptionFee` | `?float` | Optional | Max redemption fee. | getMaxRedemptionFee(): ?float | setMaxRedemptionFee(?float maxRedemptionFee): void |
| `standardMinInvestment` | `?float` | Optional | Minimum investment for standard accounts. | getStandardMinInvestment(): ?float | setStandardMinInvestment(?float standardMinInvestment): void |
| `turnover` | `?float` | Optional | Turnover. | getTurnover(): ?float | setTurnover(?float turnover): void |
| `seriesId` | `?string` | Optional | Fund's series ID. This field can be used to group multiple share classes into 1 unique fund. | getSeriesId(): ?string | setSeriesId(?string seriesId): void |
| `seriesName` | `?string` | Optional | Fund's series name. | getSeriesName(): ?string | setSeriesName(?string seriesName): void |
| `classId` | `?string` | Optional | Class ID. | getClassId(): ?string | setClassId(?string classId): void |
| `className` | `?string` | Optional | Class name. | getClassName(): ?string | setClassName(?string className): void |
| `sfdrClassification` | `?string` | Optional | SFDR classification for EU funds. Under the new classifications, a fund's strategy will labeled under either Article 6, 8 or 9. Article 6 covers funds which do not integrate any kind of sustainability into the investment process. Article 8, also known as ‘environmental and socially promoting’, applies “… where a financial product promotes, among other characteristics, environmental or social characteristics, or a combination of those characteristics, provided that the companies in which the investments are made follow good governance practices.”. Article 9, also known as ‘products targeting sustainable investments’, covers products targeting bespoke sustainable investments and applies “… where a financial product has sustainable investment as its objective and an index has been designated as a reference benchmark.” | getSfdrClassification(): ?string | setSfdrClassification(?string sfdrClassification): void |
| `currency` | `?string` | Optional | Fund's currency | getCurrency(): ?string | setCurrency(?string currency): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\MutualFundProfileDataBuilder;
use FinnhubApiLib\ApiHelper;

$mutualFundProfileData = MutualFundProfileDataBuilder::init()
    ->name('name6')
    ->category('category4')
    ->investmentSegment('investmentSegment8')
    ->totalNav(6.66)
    ->expenseRatio(30.56)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

