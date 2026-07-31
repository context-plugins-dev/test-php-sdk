
# Uspto Patent Result

*This model accepts additional fields of type array.*

## Structure

`UsptoPatentResult`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `symbol` | `?string` | Optional | Symbol. | getSymbol(): ?string | setSymbol(?string symbol): void |
| `data` | [`?(UsptoPatent[])`](../../doc/models/uspto-patent.md) | Optional | Array of patents. | getData(): ?array | setData(?array data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\UsptoPatentResultBuilder;
use FinnhubApiLib\Models\Builders\UsptoPatentBuilder;
use FinnhubApiLib\ApiHelper;

$usptoPatentResult = UsptoPatentResultBuilder::init()
    ->symbol('symbol4')
    ->data(
        [
            UsptoPatentBuilder::init()
                ->applicationNumber('applicationNumber4')
                ->companyFilingName(
                    [
                        'companyFilingName7',
                        'companyFilingName8',
                        'companyFilingName9'
                    ]
                )
                ->filingDate('filingDate6')
                ->description('description0')
                ->filingStatus('filingStatus6')
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            UsptoPatentBuilder::init()
                ->applicationNumber('applicationNumber4')
                ->companyFilingName(
                    [
                        'companyFilingName7',
                        'companyFilingName8',
                        'companyFilingName9'
                    ]
                )
                ->filingDate('filingDate6')
                ->description('description0')
                ->filingStatus('filingStatus6')
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            UsptoPatentBuilder::init()
                ->applicationNumber('applicationNumber4')
                ->companyFilingName(
                    [
                        'companyFilingName7',
                        'companyFilingName8',
                        'companyFilingName9'
                    ]
                )
                ->filingDate('filingDate6')
                ->description('description0')
                ->filingStatus('filingStatus6')
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

