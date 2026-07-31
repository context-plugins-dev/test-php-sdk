
# Symbol Change Info

*This model accepts additional fields of type array.*

## Structure

`SymbolChangeInfo`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `atDate` | `?string` | Optional | Event's date. | getAtDate(): ?string | setAtDate(?string atDate): void |
| `oldSymbol` | `?string` | Optional | Old symbol. | getOldSymbol(): ?string | setOldSymbol(?string oldSymbol): void |
| `newSymbol` | `?string` | Optional | New symbol. | getNewSymbol(): ?string | setNewSymbol(?string newSymbol): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\SymbolChangeInfoBuilder;
use FinnhubApiLib\ApiHelper;

$symbolChangeInfo = SymbolChangeInfoBuilder::init()
    ->atDate('atDate0')
    ->oldSymbol('oldSymbol4')
    ->newSymbol('newSymbol6')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

