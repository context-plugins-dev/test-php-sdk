
# Et Fs Holdings

*This model accepts additional fields of type array.*

## Structure

`EtFsHoldings`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `symbol` | `?string` | Optional | ETF symbol. | getSymbol(): ?string | setSymbol(?string symbol): void |
| `atDate` | `?DateTime` | Optional | Holdings update date. | getAtDate(): ?\DateTime | setAtDate(?\DateTime atDate): void |
| `numberOfHoldings` | `?int` | Optional | Number of holdings. | getNumberOfHoldings(): ?int | setNumberOfHoldings(?int numberOfHoldings): void |
| `holdings` | [`?(EtfHoldingsData[])`](../../doc/models/etf-holdings-data.md) | Optional | Array of holdings. | getHoldings(): ?array | setHoldings(?array holdings): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\EtFsHoldingsBuilder;
use FinnhubApiLib\Utils\DateTimeHelper;
use FinnhubApiLib\Models\Builders\EtfHoldingsDataBuilder;
use FinnhubApiLib\ApiHelper;

$etFsHoldings = EtFsHoldingsBuilder::init()
    ->symbol('symbol0')
    ->atDate(DateTimeHelper::fromSimpleDate('2016-03-13'))
    ->numberOfHoldings(80)
    ->holdings(
        [
            EtfHoldingsDataBuilder::init()
                ->symbol('symbol8')
                ->name('name6')
                ->isin('isin6')
                ->cusip('cusip4')
                ->share(146.46)
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            EtfHoldingsDataBuilder::init()
                ->symbol('symbol8')
                ->name('name6')
                ->isin('isin6')
                ->cusip('cusip4')
                ->share(146.46)
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            EtfHoldingsDataBuilder::init()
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

