
# Similarity Index

*This model accepts additional fields of type array.*

## Structure

`SimilarityIndex`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `symbol` | `?string` | Optional | Symbol. | getSymbol(): ?string | setSymbol(?string symbol): void |
| `cik` | `?string` | Optional | CIK. | getCik(): ?string | setCik(?string cik): void |
| `similarity` | [`?(SimilarityIndexInfo[])`](../../doc/models/similarity-index-info.md) | Optional | Array of filings with its cosine similarity compared to the same report of the previous year. | getSimilarity(): ?array | setSimilarity(?array similarity): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\SimilarityIndexBuilder;
use FinnhubApiLib\Models\Builders\SimilarityIndexInfoBuilder;
use FinnhubApiLib\ApiHelper;

$similarityIndex = SimilarityIndexBuilder::init()
    ->symbol('symbol4')
    ->cik('cik6')
    ->similarity(
        [
            SimilarityIndexInfoBuilder::init()
                ->cik('cik6')
                ->item1(140.48)
                ->item1A(205.54)
                ->item2(167.86)
                ->item7(69.46)
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            SimilarityIndexInfoBuilder::init()
                ->cik('cik6')
                ->item1(140.48)
                ->item1A(205.54)
                ->item2(167.86)
                ->item7(69.46)
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

