
# Stock Symbol

*This model accepts additional fields of type array.*

## Structure

`StockSymbol`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `description` | `?string` | Optional | Symbol description | getDescription(): ?string | setDescription(?string description): void |
| `displaySymbol` | `?string` | Optional | Display symbol name. | getDisplaySymbol(): ?string | setDisplaySymbol(?string displaySymbol): void |
| `symbol` | `?string` | Optional | Unique symbol used to identify this symbol used in <code>/stock/candle</code> endpoint. | getSymbol(): ?string | setSymbol(?string symbol): void |
| `type` | `?string` | Optional | Security type. | getType(): ?string | setType(?string type): void |
| `mic` | `?string` | Optional | Primary exchange's MIC. | getMic(): ?string | setMic(?string mic): void |
| `figi` | `?string` | Optional | FIGI identifier. | getFigi(): ?string | setFigi(?string figi): void |
| `shareClassFigi` | `?string` | Optional | Global Share Class FIGI. | getShareClassFigi(): ?string | setShareClassFigi(?string shareClassFigi): void |
| `currency` | `?string` | Optional | Price's currency. This might be different from the reporting currency of fundamental data. | getCurrency(): ?string | setCurrency(?string currency): void |
| `symbol2` | `?string` | Optional | Alternative ticker for exchanges with multiple tickers for 1 stock such as BSE. | getSymbol2(): ?string | setSymbol2(?string symbol2): void |
| `isin` | `?string` | Optional | ISIN. This field is only available for EU stocks and selected Asian markets. Entitlement from Finnhub is required to access this field. | getIsin(): ?string | setIsin(?string isin): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\StockSymbolBuilder;
use FinnhubApiLib\ApiHelper;

$stockSymbol = StockSymbolBuilder::init()
    ->description('description6')
    ->displaySymbol('displaySymbol6')
    ->symbol('symbol2')
    ->type('type4')
    ->mic('mic8')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

