
# In Filing Search Body

*This model accepts additional fields of type array.*

## Structure

`InFilingSearchBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `query` | `string` | Required | Search query | getQuery(): string | setQuery(string query): void |
| `filingId` | `string` | Required | Filing Id to search | getFilingId(): string | setFilingId(string filingId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\InFilingSearchBodyBuilder;
use FinnhubApiLib\ApiHelper;

$inFilingSearchBody = InFilingSearchBodyBuilder::init(
    'query6',
    'filingId2'
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

