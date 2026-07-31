
# Insider Sentiments Data

*This model accepts additional fields of type array.*

## Structure

`InsiderSentimentsData`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `symbol` | `?string` | Optional | Symbol. | getSymbol(): ?string | setSymbol(?string symbol): void |
| `year` | `?int` | Optional | Year. | getYear(): ?int | setYear(?int year): void |
| `month` | `?int` | Optional | Month. | getMonth(): ?int | setMonth(?int month): void |
| `change` | `?int` | Optional | Net buying/selling from all insiders' transactions. | getChange(): ?int | setChange(?int change): void |
| `mspr` | `?float` | Optional | Monthly share purchase ratio. | getMspr(): ?float | setMspr(?float mspr): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\InsiderSentimentsDataBuilder;
use FinnhubApiLib\ApiHelper;

$insiderSentimentsData = InsiderSentimentsDataBuilder::init()
    ->symbol('symbol8')
    ->year(122)
    ->month(90)
    ->change(72)
    ->mspr(87.92)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

