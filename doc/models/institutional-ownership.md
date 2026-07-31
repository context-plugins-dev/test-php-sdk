
# Institutional Ownership

*This model accepts additional fields of type array.*

## Structure

`InstitutionalOwnership`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `symbol` | `?string` | Optional | Symbol. | getSymbol(): ?string | setSymbol(?string symbol): void |
| `cusip` | `?string` | Optional | Cusip. | getCusip(): ?string | setCusip(?string cusip): void |
| `data` | [`?(InstitutionalOwnershipGroup[])`](../../doc/models/institutional-ownership-group.md) | Optional | Array of institutional investors. | getData(): ?array | setData(?array data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\InstitutionalOwnershipBuilder;
use FinnhubApiLib\Models\Builders\InstitutionalOwnershipGroupBuilder;
use FinnhubApiLib\Models\Builders\InstitutionalOwnershipInfoBuilder;
use FinnhubApiLib\ApiHelper;

$institutionalOwnership = InstitutionalOwnershipBuilder::init()
    ->symbol('symbol2')
    ->cusip('cusip8')
    ->data(
        [
            InstitutionalOwnershipGroupBuilder::init()
                ->reportDate('reportDate8')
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
                ->build(),
            InstitutionalOwnershipGroupBuilder::init()
                ->reportDate('reportDate8')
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
                ->build()
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

