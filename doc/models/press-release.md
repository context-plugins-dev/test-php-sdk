
# Press Release

*This model accepts additional fields of type array.*

## Structure

`PressRelease`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `symbol` | `?string` | Optional | Company symbol. | getSymbol(): ?string | setSymbol(?string symbol): void |
| `majorDevelopment` | [`?(Development[])`](../../doc/models/development.md) | Optional | Array of major developments. | getMajorDevelopment(): ?array | setMajorDevelopment(?array majorDevelopment): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\PressReleaseBuilder;
use FinnhubApiLib\Models\Builders\DevelopmentBuilder;
use FinnhubApiLib\ApiHelper;

$pressRelease = PressReleaseBuilder::init()
    ->symbol('symbol6')
    ->majorDevelopment(
        [
            DevelopmentBuilder::init()
                ->symbol('symbol2')
                ->datetime('datetime2')
                ->headline('headline0')
                ->description('description0')
                ->url('url4')
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

