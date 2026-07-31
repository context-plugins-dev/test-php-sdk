
# Fund Ownership

*This model accepts additional fields of type array.*

## Structure

`FundOwnership`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `symbol` | `?string` | Optional | Symbol of the company. | getSymbol(): ?string | setSymbol(?string symbol): void |
| `ownership` | [`?(FundOwnershipInfo[])`](../../doc/models/fund-ownership-info.md) | Optional | Array of investors with detailed information about their holdings. | getOwnership(): ?array | setOwnership(?array ownership): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\FundOwnershipBuilder;
use FinnhubApiLib\Models\Builders\FundOwnershipInfoBuilder;
use FinnhubApiLib\Utils\DateTimeHelper;
use FinnhubApiLib\ApiHelper;

$fundOwnership = FundOwnershipBuilder::init()
    ->symbol('symbol2')
    ->ownership(
        [
            FundOwnershipInfoBuilder::init()
                ->name('name4')
                ->share(114)
                ->change(62)
                ->filingDate(DateTimeHelper::fromSimpleDate('2016-03-13'))
                ->portfolioPercent(199.3)
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            FundOwnershipInfoBuilder::init()
                ->name('name4')
                ->share(114)
                ->change(62)
                ->filingDate(DateTimeHelper::fromSimpleDate('2016-03-13'))
                ->portfolioPercent(199.3)
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

