
# Earnings Call Transcripts List

*This model accepts additional fields of type array.*

## Structure

`EarningsCallTranscriptsList`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `symbol` | `?string` | Optional | Company symbol. | getSymbol(): ?string | setSymbol(?string symbol): void |
| `transcripts` | [`?(StockTranscripts[])`](../../doc/models/stock-transcripts.md) | Optional | Array of transcripts' metadata | getTranscripts(): ?array | setTranscripts(?array transcripts): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\EarningsCallTranscriptsListBuilder;
use FinnhubApiLib\Models\Builders\StockTranscriptsBuilder;
use FinnhubApiLib\ApiHelper;

$earningsCallTranscriptsList = EarningsCallTranscriptsListBuilder::init()
    ->symbol('symbol8')
    ->transcripts(
        [
            StockTranscriptsBuilder::init()
                ->id('id8')
                ->title('title4')
                ->time('time8')
                ->year(172)
                ->quarter(4)
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            StockTranscriptsBuilder::init()
                ->id('id8')
                ->title('title4')
                ->time('time8')
                ->year(172)
                ->quarter(4)
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

