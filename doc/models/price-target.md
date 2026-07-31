
# Price Target

*This model accepts additional fields of type array.*

## Structure

`PriceTarget`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `symbol` | `?string` | Optional | Company symbol. | getSymbol(): ?string | setSymbol(?string symbol): void |
| `targetHigh` | `?float` | Optional | Highes analysts' target. | getTargetHigh(): ?float | setTargetHigh(?float targetHigh): void |
| `targetLow` | `?float` | Optional | Lowest analysts' target. | getTargetLow(): ?float | setTargetLow(?float targetLow): void |
| `targetMean` | `?float` | Optional | Mean of all analysts' targets. | getTargetMean(): ?float | setTargetMean(?float targetMean): void |
| `targetMedian` | `?float` | Optional | Median of all analysts' targets. | getTargetMedian(): ?float | setTargetMedian(?float targetMedian): void |
| `numberAnalysts` | `?int` | Optional | Number of Analysts. | getNumberAnalysts(): ?int | setNumberAnalysts(?int numberAnalysts): void |
| `lastUpdated` | `?string` | Optional | Updated time of the data | getLastUpdated(): ?string | setLastUpdated(?string lastUpdated): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\PriceTargetBuilder;
use FinnhubApiLib\ApiHelper;

$priceTarget = PriceTargetBuilder::init()
    ->symbol('symbol4')
    ->targetHigh(246.66)
    ->targetLow(166.04)
    ->targetMean(92.22)
    ->targetMedian(36.52)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

