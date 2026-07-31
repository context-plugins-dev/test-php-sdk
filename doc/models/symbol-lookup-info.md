
# Symbol Lookup Info

*This model accepts additional fields of type array.*

## Structure

`SymbolLookupInfo`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `description` | `?string` | Optional | Symbol description | getDescription(): ?string | setDescription(?string description): void |
| `displaySymbol` | `?string` | Optional | Display symbol name. | getDisplaySymbol(): ?string | setDisplaySymbol(?string displaySymbol): void |
| `symbol` | `?string` | Optional | Unique symbol used to identify this symbol used in <code>/stock/candle</code> endpoint. | getSymbol(): ?string | setSymbol(?string symbol): void |
| `type` | `?string` | Optional | Security type. | getType(): ?string | setType(?string type): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\SymbolLookupInfoBuilder;
use FinnhubApiLib\ApiHelper;

$symbolLookupInfo = SymbolLookupInfoBuilder::init()
    ->description('description6')
    ->displaySymbol('displaySymbol8')
    ->symbol('symbol4')
    ->type('type6')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

