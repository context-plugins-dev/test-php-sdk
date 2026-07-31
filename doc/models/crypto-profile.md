
# Crypto Profile

*This model accepts additional fields of type array.*

## Structure

`CryptoProfile`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `longName` | `?string` | Optional | Long name. | getLongName(): ?string | setLongName(?string longName): void |
| `name` | `?string` | Optional | Name. | getName(): ?string | setName(?string name): void |
| `description` | `?string` | Optional | Description. | getDescription(): ?string | setDescription(?string description): void |
| `website` | `?string` | Optional | Project's website. | getWebsite(): ?string | setWebsite(?string website): void |
| `marketCap` | `?float` | Optional | Market capitalization. | getMarketCap(): ?float | setMarketCap(?float marketCap): void |
| `totalSupply` | `?float` | Optional | Total supply. | getTotalSupply(): ?float | setTotalSupply(?float totalSupply): void |
| `maxSupply` | `?float` | Optional | Max supply. | getMaxSupply(): ?float | setMaxSupply(?float maxSupply): void |
| `circulatingSupply` | `?float` | Optional | Circulating supply. | getCirculatingSupply(): ?float | setCirculatingSupply(?float circulatingSupply): void |
| `logo` | `?string` | Optional | Logo image. | getLogo(): ?string | setLogo(?string logo): void |
| `launchDate` | `?string` | Optional | Launch date. | getLaunchDate(): ?string | setLaunchDate(?string launchDate): void |
| `proofType` | `?string` | Optional | Proof type. | getProofType(): ?string | setProofType(?string proofType): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\CryptoProfileBuilder;
use FinnhubApiLib\ApiHelper;

$cryptoProfile = CryptoProfileBuilder::init()
    ->longName('longName4')
    ->name('name4')
    ->description('description4')
    ->website('website0')
    ->marketCap(132.1)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

