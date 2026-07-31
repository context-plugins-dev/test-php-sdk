
# Pattern Recognition

*This model accepts additional fields of type array.*

## Structure

`PatternRecognition`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `points` | `?(array[])` | Optional | Array of patterns. | getPoints(): ?array | setPoints(?array points): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\PatternRecognitionBuilder;
use FinnhubApiLib\ApiHelper;

$patternRecognition = PatternRecognitionBuilder::init()
    ->points(
        [
            ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'),
            ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'),
            ApiHelper::deserialize('{"key1":"val1","key2":"val2"}')
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

