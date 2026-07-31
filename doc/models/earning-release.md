
# Earning Release

*This model accepts additional fields of type array.*

## Structure

`EarningRelease`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `symbol` | `?string` | Optional | Symbol. | getSymbol(): ?string | setSymbol(?string symbol): void |
| `date` | `?DateTime` | Optional | Date. | getDate(): ?\DateTime | setDate(?\DateTime date): void |
| `hour` | `?string` | Optional | Indicates whether the earnings is announced before market open(<code>bmo</code>), after market close(<code>amc</code>), or during market hour(<code>dmh</code>). | getHour(): ?string | setHour(?string hour): void |
| `year` | `?int` | Optional | Earnings year. | getYear(): ?int | setYear(?int year): void |
| `quarter` | `?int` | Optional | Earnings quarter. | getQuarter(): ?int | setQuarter(?int quarter): void |
| `epsEstimate` | `?float` | Optional | EPS estimate. | getEpsEstimate(): ?float | setEpsEstimate(?float epsEstimate): void |
| `epsActual` | `?float` | Optional | EPS actual. | getEpsActual(): ?float | setEpsActual(?float epsActual): void |
| `revenueEstimate` | `?float` | Optional | Revenue estimate including Finnhub's proprietary estimates. | getRevenueEstimate(): ?float | setRevenueEstimate(?float revenueEstimate): void |
| `revenueActual` | `?float` | Optional | Revenue actual. | getRevenueActual(): ?float | setRevenueActual(?float revenueActual): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\EarningReleaseBuilder;
use FinnhubApiLib\Utils\DateTimeHelper;
use FinnhubApiLib\ApiHelper;

$earningRelease = EarningReleaseBuilder::init()
    ->symbol('symbol2')
    ->date(DateTimeHelper::fromSimpleDate('2016-03-13'))
    ->hour('hour6')
    ->year(216)
    ->quarter(136)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

