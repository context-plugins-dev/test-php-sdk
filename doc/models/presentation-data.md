
# Presentation Data

*This model accepts additional fields of type array.*

## Structure

`PresentationData`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `quarter` | `?int` | Optional | Quarter | getQuarter(): ?int | setQuarter(?int quarter): void |
| `year` | `?int` | Optional | Year | getYear(): ?int | setYear(?int year): void |
| `url` | `?string` | Optional | Presentation url | getUrl(): ?string | setUrl(?string url): void |
| `title` | `?string` | Optional | Title | getTitle(): ?string | setTitle(?string title): void |
| `atTime` | `?string` | Optional | At Time. | getAtTime(): ?string | setAtTime(?string atTime): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\PresentationDataBuilder;
use FinnhubApiLib\ApiHelper;

$presentationData = PresentationDataBuilder::init()
    ->quarter(96)
    ->year(80)
    ->url('url6')
    ->title('title8')
    ->atTime('atTime2')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

