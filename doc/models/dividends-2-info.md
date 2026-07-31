
# Dividends 2 Info

*This model accepts additional fields of type array.*

## Structure

`Dividends2Info`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `exDate` | `?DateTime` | Optional | Ex-Dividend date. | getExDate(): ?\DateTime | setExDate(?\DateTime exDate): void |
| `amount` | `?float` | Optional | Amount in local currency. | getAmount(): ?float | setAmount(?float amount): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\Dividends2InfoBuilder;
use FinnhubApiLib\Utils\DateTimeHelper;
use FinnhubApiLib\ApiHelper;

$dividends2Info = Dividends2InfoBuilder::init()
    ->exDate(DateTimeHelper::fromSimpleDate('2016-03-13'))
    ->amount(180.78)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

