
# Ipo Event

*This model accepts additional fields of type array.*

## Structure

`IpoEvent`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `symbol` | `?string` | Optional | Symbol. | getSymbol(): ?string | setSymbol(?string symbol): void |
| `date` | `?DateTime` | Optional | IPO date. | getDate(): ?\DateTime | setDate(?\DateTime date): void |
| `exchange` | `?string` | Optional | Exchange. | getExchange(): ?string | setExchange(?string exchange): void |
| `name` | `?string` | Optional | Company's name. | getName(): ?string | setName(?string name): void |
| `status` | `?string` | Optional | IPO status. Can take 1 of the following values: <code>expected</code>,<code>priced</code>,<code>withdrawn</code>,<code>filed</code> | getStatus(): ?string | setStatus(?string status): void |
| `price` | `?string` | Optional | Projected price or price range. | getPrice(): ?string | setPrice(?string price): void |
| `numberOfShares` | `?float` | Optional | Number of shares offered during the IPO. | getNumberOfShares(): ?float | setNumberOfShares(?float numberOfShares): void |
| `totalSharesValue` | `?float` | Optional | Total shares value. | getTotalSharesValue(): ?float | setTotalSharesValue(?float totalSharesValue): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\IpoEventBuilder;
use FinnhubApiLib\Utils\DateTimeHelper;
use FinnhubApiLib\ApiHelper;

$ipoEvent = IpoEventBuilder::init()
    ->symbol('symbol6')
    ->date(DateTimeHelper::fromSimpleDate('2016-03-13'))
    ->exchange('exchange6')
    ->name('name2')
    ->status('status6')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

