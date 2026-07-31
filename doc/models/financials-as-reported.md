
# Financials as Reported

*This model accepts additional fields of type array.*

## Structure

`FinancialsAsReported`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `symbol` | `?string` | Optional | Symbol | getSymbol(): ?string | setSymbol(?string symbol): void |
| `cik` | `?string` | Optional | CIK | getCik(): ?string | setCik(?string cik): void |
| `data` | [`?(Report[])`](../../doc/models/report.md) | Optional | Array of filings. | getData(): ?array | setData(?array data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\FinancialsAsReportedBuilder;
use FinnhubApiLib\Models\Builders\ReportBuilder;
use FinnhubApiLib\ApiHelper;

$financialsAsReported = FinancialsAsReportedBuilder::init()
    ->symbol('symbol6')
    ->cik('cik6')
    ->data(
        [
            ReportBuilder::init()
                ->accessNumber('accessNumber6')
                ->symbol('symbol2')
                ->cik('cik2')
                ->year(34)
                ->quarter(114)
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            ReportBuilder::init()
                ->accessNumber('accessNumber6')
                ->symbol('symbol2')
                ->cik('cik2')
                ->year(34)
                ->quarter(114)
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

