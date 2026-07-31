
# Last Bid Ask

*This model accepts additional fields of type array.*

## Structure

`LastBidAsk`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `b` | `?float` | Optional | Bid price. | getB(): ?float | setB(?float b): void |
| `a` | `?float` | Optional | Ask price. | getA(): ?float | setA(?float a): void |
| `bv` | `?float` | Optional | Bid volume. | getBv(): ?float | setBv(?float bv): void |
| `av` | `?float` | Optional | Ask volume. | getAv(): ?float | setAv(?float av): void |
| `t` | `?int` | Optional | Reference UNIX timestamp in ms. | getT(): ?int | setT(?int t): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\LastBidAskBuilder;
use FinnhubApiLib\ApiHelper;

$lastBidAsk = LastBidAskBuilder::init()
    ->b(95.84)
    ->a(121.88)
    ->bv(77.92)
    ->av(118.72)
    ->t(18)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

