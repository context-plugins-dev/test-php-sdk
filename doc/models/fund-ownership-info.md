
# Fund Ownership Info

*This model accepts additional fields of type array.*

## Structure

`FundOwnershipInfo`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `name` | `?string` | Optional | Investor's name. | getName(): ?string | setName(?string name): void |
| `share` | `?int` | Optional | Number of shares held by the investor. | getShare(): ?int | setShare(?int share): void |
| `change` | `?int` | Optional | Number of share changed (net buy or sell) from the last period. | getChange(): ?int | setChange(?int change): void |
| `filingDate` | `?DateTime` | Optional | Filing date. | getFilingDate(): ?\DateTime | setFilingDate(?\DateTime filingDate): void |
| `portfolioPercent` | `?float` | Optional | Percent of the fund's portfolio comprised of the company's share. | getPortfolioPercent(): ?float | setPortfolioPercent(?float portfolioPercent): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\FundOwnershipInfoBuilder;
use FinnhubApiLib\Utils\DateTimeHelper;
use FinnhubApiLib\ApiHelper;

$fundOwnershipInfo = FundOwnershipInfoBuilder::init()
    ->name('name6')
    ->share(34)
    ->change(170)
    ->filingDate(DateTimeHelper::fromSimpleDate('2016-03-13'))
    ->portfolioPercent(236.22)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

