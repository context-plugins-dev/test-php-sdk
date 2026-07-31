
# Market Status

*This model accepts additional fields of type array.*

## Structure

`MarketStatus`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `exchange` | `?string` | Optional | Exchange. | getExchange(): ?string | setExchange(?string exchange): void |
| `timezone` | `?string` | Optional | Timezone. | getTimezone(): ?string | setTimezone(?string timezone): void |
| `session` | `?string` | Optional | Market session. Can be 1 of the following values: <code>pre-market</code>,<code>regular</code>,<code>post-market</code> or <code>null</code> if the market is closed. | getSession(): ?string | setSession(?string session): void |
| `holiday` | `?string` | Optional | Holiday event. | getHoliday(): ?string | setHoliday(?string holiday): void |
| `isOpen` | `?bool` | Optional | Whether the market is open at the moment. | getIsOpen(): ?bool | setIsOpen(?bool isOpen): void |
| `t` | `?int` | Optional | Current timestamp. | getT(): ?int | setT(?int t): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\MarketStatusBuilder;
use FinnhubApiLib\ApiHelper;

$marketStatus = MarketStatusBuilder::init()
    ->exchange('exchange0')
    ->timezone('timezone6')
    ->session('session8')
    ->holiday('holiday8')
    ->isOpen(false)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

