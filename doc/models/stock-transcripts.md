
# Stock Transcripts

*This model accepts additional fields of type array.*

## Structure

`StockTranscripts`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `?string` | Optional | Transcript's ID used to get the <a href="#transcripts">full transcript</a>. | getId(): ?string | setId(?string id): void |
| `title` | `?string` | Optional | Title. | getTitle(): ?string | setTitle(?string title): void |
| `time` | `?string` | Optional | Time of the event. | getTime(): ?string | setTime(?string time): void |
| `year` | `?int` | Optional | Year of earnings result in the case of earnings call transcript. | getYear(): ?int | setYear(?int year): void |
| `quarter` | `?int` | Optional | Quarter of earnings result in the case of earnings call transcript. | getQuarter(): ?int | setQuarter(?int quarter): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\StockTranscriptsBuilder;
use FinnhubApiLib\ApiHelper;

$stockTranscripts = StockTranscriptsBuilder::init()
    ->id('id4')
    ->title('title0')
    ->time('time4')
    ->year(148)
    ->quarter(28)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

