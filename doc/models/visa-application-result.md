
# Visa Application Result

*This model accepts additional fields of type array.*

## Structure

`VisaApplicationResult`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `symbol` | `?string` | Optional | Symbol. | getSymbol(): ?string | setSymbol(?string symbol): void |
| `data` | [`?(VisaApplication[])`](../../doc/models/visa-application.md) | Optional | Array of H1b and Permanent visa applications. | getData(): ?array | setData(?array data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\VisaApplicationResultBuilder;
use FinnhubApiLib\Models\Builders\VisaApplicationBuilder;
use FinnhubApiLib\ApiHelper;

$visaApplicationResult = VisaApplicationResultBuilder::init()
    ->symbol('symbol8')
    ->data(
        [
            VisaApplicationBuilder::init()
                ->year(34)
                ->quarter(114)
                ->symbol('symbol2')
                ->caseNumber('caseNumber6')
                ->caseStatus('caseStatus6')
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            VisaApplicationBuilder::init()
                ->year(34)
                ->quarter(114)
                ->symbol('symbol2')
                ->caseNumber('caseNumber6')
                ->caseStatus('caseStatus6')
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            VisaApplicationBuilder::init()
                ->year(34)
                ->quarter(114)
                ->symbol('symbol2')
                ->caseNumber('caseNumber6')
                ->caseStatus('caseStatus6')
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

