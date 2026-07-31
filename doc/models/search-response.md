
# Search Response

*This model accepts additional fields of type array.*

## Structure

`SearchResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `count` | `?int` | Optional | Total filing matched your search criteria. | getCount(): ?int | setCount(?int count): void |
| `took` | `?int` | Optional | Time took to execute your search query on our server, value in ms. | getTook(): ?int | setTook(?int took): void |
| `page` | `?int` | Optional | Current search page | getPage(): ?int | setPage(?int page): void |
| `filings` | [`?(FilingResponse[])`](../../doc/models/filing-response.md) | Optional | Filing match your search criteria. | getFilings(): ?array | setFilings(?array filings): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\SearchResponseBuilder;
use FinnhubApiLib\Models\Builders\FilingResponseBuilder;
use FinnhubApiLib\ApiHelper;

$searchResponse = SearchResponseBuilder::init()
    ->count(120)
    ->took(14)
    ->page(90)
    ->filings(
        [
            FilingResponseBuilder::init()
                ->filingId('filingId6')
                ->title('title6')
                ->filerId('filerId4')
                ->symbol(ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->name('name0')
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            FilingResponseBuilder::init()
                ->filingId('filingId6')
                ->title('title6')
                ->filerId('filerId4')
                ->symbol(ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->name('name0')
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

