
# Development

*This model accepts additional fields of type array.*

## Structure

`Development`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `symbol` | `?string` | Optional | Company symbol. | getSymbol(): ?string | setSymbol(?string symbol): void |
| `datetime` | `?string` | Optional | Published time in <code>YYYY-MM-DD HH:MM:SS</code> format. | getDatetime(): ?string | setDatetime(?string datetime): void |
| `headline` | `?string` | Optional | Development headline. | getHeadline(): ?string | setHeadline(?string headline): void |
| `description` | `?string` | Optional | Development description. | getDescription(): ?string | setDescription(?string description): void |
| `url` | `?string` | Optional | URL. | getUrl(): ?string | setUrl(?string url): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\DevelopmentBuilder;
use FinnhubApiLib\ApiHelper;

$development = DevelopmentBuilder::init()
    ->symbol('symbol0')
    ->datetime('datetime0')
    ->headline('headline2')
    ->description('description8')
    ->url('url2')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

