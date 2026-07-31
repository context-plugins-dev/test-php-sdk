
# Ownership

*This model accepts additional fields of type array.*

## Structure

`Ownership`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `symbol` | `?string` | Optional | Symbol of the company. | getSymbol(): ?string | setSymbol(?string symbol): void |
| `ownership` | [`?(OwnershipInfo[])`](../../doc/models/ownership-info.md) | Optional | Array of investors with detailed information about their holdings. | getOwnership(): ?array | setOwnership(?array ownership): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\OwnershipBuilder;
use FinnhubApiLib\Models\Builders\OwnershipInfoBuilder;
use FinnhubApiLib\Utils\DateTimeHelper;
use FinnhubApiLib\ApiHelper;

$ownership = OwnershipBuilder::init()
    ->symbol('symbol6')
    ->ownership(
        [
            OwnershipInfoBuilder::init()
                ->name('name4')
                ->share(114)
                ->change(62)
                ->filingDate(DateTimeHelper::fromSimpleDate('2016-03-13'))
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            OwnershipInfoBuilder::init()
                ->name('name4')
                ->share(114)
                ->change(62)
                ->filingDate(DateTimeHelper::fromSimpleDate('2016-03-13'))
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            OwnershipInfoBuilder::init()
                ->name('name4')
                ->share(114)
                ->change(62)
                ->filingDate(DateTimeHelper::fromSimpleDate('2016-03-13'))
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

