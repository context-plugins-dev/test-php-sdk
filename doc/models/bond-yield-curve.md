
# Bond Yield Curve

*This model accepts additional fields of type array.*

## Structure

`BondYieldCurve`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `data` | [`?(BondYieldCurveInfo[])`](../../doc/models/bond-yield-curve-info.md) | Optional | Array of data. | getData(): ?array | setData(?array data): void |
| `code` | `?string` | Optional | Bond's code | getCode(): ?string | setCode(?string code): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\BondYieldCurveBuilder;
use FinnhubApiLib\Models\Builders\BondYieldCurveInfoBuilder;
use FinnhubApiLib\ApiHelper;

$bondYieldCurve = BondYieldCurveBuilder::init()
    ->data(
        [
            BondYieldCurveInfoBuilder::init()
                ->d('d8')
                ->v(123.74)
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            BondYieldCurveInfoBuilder::init()
                ->d('d8')
                ->v(123.74)
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            BondYieldCurveInfoBuilder::init()
                ->d('d8')
                ->v(123.74)
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->code('code2')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

