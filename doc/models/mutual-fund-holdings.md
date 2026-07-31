
# Mutual Fund Holdings

*This model accepts additional fields of type array.*

## Structure

`MutualFundHoldings`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `symbol` | `?string` | Optional | Symbol. | getSymbol(): ?string | setSymbol(?string symbol): void |
| `atDate` | `?DateTime` | Optional | Holdings update date. | getAtDate(): ?\DateTime | setAtDate(?\DateTime atDate): void |
| `numberOfHoldings` | `?int` | Optional | Number of holdings. | getNumberOfHoldings(): ?int | setNumberOfHoldings(?int numberOfHoldings): void |
| `holdings` | [`?(MutualFundHoldingsData[])`](../../doc/models/mutual-fund-holdings-data.md) | Optional | Array of holdings. | getHoldings(): ?array | setHoldings(?array holdings): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\MutualFundHoldingsBuilder;
use FinnhubApiLib\Utils\DateTimeHelper;
use FinnhubApiLib\Models\Builders\MutualFundHoldingsDataBuilder;
use FinnhubApiLib\ApiHelper;

$mutualFundHoldings = MutualFundHoldingsBuilder::init()
    ->symbol('symbol4')
    ->atDate(DateTimeHelper::fromSimpleDate('2016-03-13'))
    ->numberOfHoldings(4)
    ->holdings(
        [
            MutualFundHoldingsDataBuilder::init()
                ->symbol('symbol8')
                ->name('name6')
                ->isin('isin6')
                ->cusip('cusip4')
                ->share(146.46)
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

