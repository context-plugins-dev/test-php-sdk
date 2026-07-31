
# Isin Change

*This model accepts additional fields of type array.*

## Structure

`IsinChange`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `fromDate` | `?string` | Optional | From date. | getFromDate(): ?string | setFromDate(?string fromDate): void |
| `toDate` | `?string` | Optional | To date. | getToDate(): ?string | setToDate(?string toDate): void |
| `data` | [`?(IsinChangeInfo[])`](../../doc/models/isin-change-info.md) | Optional | Array of ISIN change events. | getData(): ?array | setData(?array data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\IsinChangeBuilder;
use FinnhubApiLib\Models\Builders\IsinChangeInfoBuilder;
use FinnhubApiLib\ApiHelper;

$isinChange = IsinChangeBuilder::init()
    ->fromDate('fromDate2')
    ->toDate('toDate6')
    ->data(
        [
            IsinChangeInfoBuilder::init()
                ->atDate('atDate6')
                ->oldIsin('oldIsin8')
                ->newIsin('newIsin0')
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            IsinChangeInfoBuilder::init()
                ->atDate('atDate6')
                ->oldIsin('oldIsin8')
                ->newIsin('newIsin0')
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            IsinChangeInfoBuilder::init()
                ->atDate('atDate6')
                ->oldIsin('oldIsin8')
                ->newIsin('newIsin0')
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

