
# Institutional Ownership Group

*This model accepts additional fields of type array.*

## Structure

`InstitutionalOwnershipGroup`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `reportDate` | `?string` | Optional | Report date. | getReportDate(): ?string | setReportDate(?string reportDate): void |
| `ownership` | [`?(InstitutionalOwnershipInfo[])`](../../doc/models/institutional-ownership-info.md) | Optional | Array of institutional investors. | getOwnership(): ?array | setOwnership(?array ownership): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\InstitutionalOwnershipGroupBuilder;
use FinnhubApiLib\Models\Builders\InstitutionalOwnershipInfoBuilder;
use FinnhubApiLib\ApiHelper;

$institutionalOwnershipGroup = InstitutionalOwnershipGroupBuilder::init()
    ->reportDate('reportDate2')
    ->ownership(
        [
            InstitutionalOwnershipInfoBuilder::init()
                ->cik('cik6')
                ->name('name4')
                ->putCall('putCall4')
                ->change(79.98)
                ->noVoting(195.18)
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            InstitutionalOwnershipInfoBuilder::init()
                ->cik('cik6')
                ->name('name4')
                ->putCall('putCall4')
                ->change(79.98)
                ->noVoting(195.18)
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

