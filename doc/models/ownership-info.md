
# Ownership Info

*This model accepts additional fields of type array.*

## Structure

`OwnershipInfo`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `name` | `?string` | Optional | Investor's name. | getName(): ?string | setName(?string name): void |
| `share` | `?int` | Optional | Number of shares held by the investor. | getShare(): ?int | setShare(?int share): void |
| `change` | `?int` | Optional | Number of share changed (net buy or sell) from the last period. | getChange(): ?int | setChange(?int change): void |
| `filingDate` | `?DateTime` | Optional | Filing date. | getFilingDate(): ?\DateTime | setFilingDate(?\DateTime filingDate): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\OwnershipInfoBuilder;
use FinnhubApiLib\Utils\DateTimeHelper;
use FinnhubApiLib\ApiHelper;

$ownershipInfo = OwnershipInfoBuilder::init()
    ->name('name8')
    ->share(90)
    ->change(38)
    ->filingDate(DateTimeHelper::fromSimpleDate('2016-03-13'))
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

