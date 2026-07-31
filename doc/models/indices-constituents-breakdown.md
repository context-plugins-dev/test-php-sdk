
# Indices Constituents Breakdown

*This model accepts additional fields of type array.*

## Structure

`IndicesConstituentsBreakdown`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `symbol` | `?string` | Optional | Symbol. | getSymbol(): ?string | setSymbol(?string symbol): void |
| `name` | `?string` | Optional | Name. | getName(): ?string | setName(?string name): void |
| `isin` | `?string` | Optional | ISIN. | getIsin(): ?string | setIsin(?string isin): void |
| `cusip` | `?string` | Optional | Cusip. | getCusip(): ?string | setCusip(?string cusip): void |
| `shareClassFigi` | `?string` | Optional | Global Share Class FIGI. | getShareClassFigi(): ?string | setShareClassFigi(?string shareClassFigi): void |
| `weight` | `?float` | Optional | Weight. | getWeight(): ?float | setWeight(?float weight): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\IndicesConstituentsBreakdownBuilder;
use FinnhubApiLib\ApiHelper;

$indicesConstituentsBreakdown = IndicesConstituentsBreakdownBuilder::init()
    ->symbol('symbol6')
    ->name('name4')
    ->isin('isin4')
    ->cusip('cusip2')
    ->shareClassFigi('shareClassFIGI4')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

