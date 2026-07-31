
# Lobbying Result

*This model accepts additional fields of type array.*

## Structure

`LobbyingResult`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `symbol` | `?string` | Optional | Symbol. | getSymbol(): ?string | setSymbol(?string symbol): void |
| `data` | [`?(LobbyingData[])`](../../doc/models/lobbying-data.md) | Optional | Array of lobbying activities. | getData(): ?array | setData(?array data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\LobbyingResultBuilder;
use FinnhubApiLib\Models\Builders\LobbyingDataBuilder;
use FinnhubApiLib\ApiHelper;

$lobbyingResult = LobbyingResultBuilder::init()
    ->symbol('symbol6')
    ->data(
        [
            LobbyingDataBuilder::init()
                ->symbol('symbol2')
                ->name('name0')
                ->description('description0')
                ->country('country4')
                ->year(34)
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            LobbyingDataBuilder::init()
                ->symbol('symbol2')
                ->name('name0')
                ->description('description0')
                ->country('country4')
                ->year(34)
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

