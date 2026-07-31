
# Congressional Transaction

*This model accepts additional fields of type array.*

## Structure

`CongressionalTransaction`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `amountFrom` | `?float` | Optional | Transaction amount from. | getAmountFrom(): ?float | setAmountFrom(?float amountFrom): void |
| `amountTo` | `?float` | Optional | Transaction amount to. | getAmountTo(): ?float | setAmountTo(?float amountTo): void |
| `assetName` | `?string` | Optional | Asset name. | getAssetName(): ?string | setAssetName(?string assetName): void |
| `filingDate` | `?string` | Optional | Filing date. | getFilingDate(): ?string | setFilingDate(?string filingDate): void |
| `name` | `?string` | Optional | Name of the representative. | getName(): ?string | setName(?string name): void |
| `ownerType` | `?string` | Optional | Owner Type. | getOwnerType(): ?string | setOwnerType(?string ownerType): void |
| `position` | `?string` | Optional | Position. | getPosition(): ?string | setPosition(?string position): void |
| `symbol` | `?string` | Optional | Symbol. | getSymbol(): ?string | setSymbol(?string symbol): void |
| `transactionDate` | `?string` | Optional | Transaction date. | getTransactionDate(): ?string | setTransactionDate(?string transactionDate): void |
| `transactionType` | `?string` | Optional | Transaction type <code>Sale</code> or <code>Purchase</code>. | getTransactionType(): ?string | setTransactionType(?string transactionType): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\CongressionalTransactionBuilder;
use FinnhubApiLib\ApiHelper;

$congressionalTransaction = CongressionalTransactionBuilder::init()
    ->amountFrom(104.14)
    ->amountTo(198.76)
    ->assetName('assetName2')
    ->filingDate('filingDate8')
    ->name('name2')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

