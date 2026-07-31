
# Forex Symbol

*This model accepts additional fields of type array.*

## Structure

`ForexSymbol`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `description` | `?string` | Optional | Symbol description | getDescription(): ?string | setDescription(?string description): void |
| `displaySymbol` | `?string` | Optional | Display symbol name. | getDisplaySymbol(): ?string | setDisplaySymbol(?string displaySymbol): void |
| `symbol` | `?string` | Optional | Unique symbol used to identify this symbol used in <code>/forex/candle</code> endpoint. | getSymbol(): ?string | setSymbol(?string symbol): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\ForexSymbolBuilder;
use FinnhubApiLib\ApiHelper;

$forexSymbol = ForexSymbolBuilder::init()
    ->description('description2')
    ->displaySymbol('displaySymbol4')
    ->symbol('symbol0')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

