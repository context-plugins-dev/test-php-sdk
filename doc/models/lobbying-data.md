
# Lobbying Data

*This model accepts additional fields of type array.*

## Structure

`LobbyingData`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `symbol` | `?string` | Optional | Symbol. | getSymbol(): ?string | setSymbol(?string symbol): void |
| `name` | `?string` | Optional | Company's name. | getName(): ?string | setName(?string name): void |
| `description` | `?string` | Optional | Description. | getDescription(): ?string | setDescription(?string description): void |
| `country` | `?string` | Optional | Country. | getCountry(): ?string | setCountry(?string country): void |
| `year` | `?int` | Optional | Year. | getYear(): ?int | setYear(?int year): void |
| `period` | `?string` | Optional | Period. | getPeriod(): ?string | setPeriod(?string period): void |
| `income` | `?float` | Optional | Income reported by lobbying firms. | getIncome(): ?float | setIncome(?float income): void |
| `expenses` | `?float` | Optional | Expenses reported by the company. | getExpenses(): ?float | setExpenses(?float expenses): void |
| `documentUrl` | `?string` | Optional | Document's URL. | getDocumentUrl(): ?string | setDocumentUrl(?string documentUrl): void |
| `postedName` | `?string` | Optional | Posted name. | getPostedName(): ?string | setPostedName(?string postedName): void |
| `date` | `?string` | Optional | Date. | getDate(): ?string | setDate(?string date): void |
| `clientId` | `?string` | Optional | Client ID. | getClientId(): ?string | setClientId(?string clientId): void |
| `registrantId` | `?string` | Optional | Registrant ID. | getRegistrantId(): ?string | setRegistrantId(?string registrantId): void |
| `senateId` | `?string` | Optional | Senate ID. | getSenateId(): ?string | setSenateId(?string senateId): void |
| `houseregistrantId` | `?string` | Optional | House registrant ID. | getHouseregistrantId(): ?string | setHouseregistrantId(?string houseregistrantId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\LobbyingDataBuilder;
use FinnhubApiLib\ApiHelper;

$lobbyingData = LobbyingDataBuilder::init()
    ->symbol('symbol0')
    ->name('name8')
    ->description('description2')
    ->country('country2')
    ->year(254)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

