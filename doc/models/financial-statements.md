
# Financial Statements

*This model accepts additional fields of type array.*

## Structure

`FinancialStatements`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `symbol` | `?string` | Optional | Symbol of the company. | getSymbol(): ?string | setSymbol(?string symbol): void |
| `financials` | `?(array[])` | Optional | An array of map of key, value pairs containing the data for each period. | getFinancials(): ?array | setFinancials(?array financials): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\FinancialStatementsBuilder;
use FinnhubApiLib\ApiHelper;

$financialStatements = FinancialStatementsBuilder::init()
    ->symbol('symbol2')
    ->financials(
        [
            ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'),
            ApiHelper::deserialize('{"key1":"val1","key2":"val2"}')
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

