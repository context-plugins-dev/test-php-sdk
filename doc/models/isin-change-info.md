
# Isin Change Info

*This model accepts additional fields of type array.*

## Structure

`IsinChangeInfo`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `atDate` | `?string` | Optional | Event's date. | getAtDate(): ?string | setAtDate(?string atDate): void |
| `oldIsin` | `?string` | Optional | Old ISIN. | getOldIsin(): ?string | setOldIsin(?string oldIsin): void |
| `newIsin` | `?string` | Optional | New ISIN. | getNewIsin(): ?string | setNewIsin(?string newIsin): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\IsinChangeInfoBuilder;
use FinnhubApiLib\ApiHelper;

$isinChangeInfo = IsinChangeInfoBuilder::init()
    ->atDate('atDate2')
    ->oldIsin('oldIsin4')
    ->newIsin('newIsin4')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

