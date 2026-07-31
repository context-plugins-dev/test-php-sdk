
# Key Customers Suppliers

*This model accepts additional fields of type array.*

## Structure

`KeyCustomersSuppliers`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `symbol` | `?string` | Optional | Symbol | getSymbol(): ?string | setSymbol(?string symbol): void |
| `name` | `?string` | Optional | Name | getName(): ?string | setName(?string name): void |
| `country` | `?string` | Optional | Country | getCountry(): ?string | setCountry(?string country): void |
| `industry` | `?string` | Optional | Industry | getIndustry(): ?string | setIndustry(?string industry): void |
| `customer` | `?bool` | Optional | Whether the company is a customer. | getCustomer(): ?bool | setCustomer(?bool customer): void |
| `supplier` | `?bool` | Optional | Whether the company is a supplier | getSupplier(): ?bool | setSupplier(?bool supplier): void |
| `oneMonthCorrelation` | `?float` | Optional | 1-month price correlation | getOneMonthCorrelation(): ?float | setOneMonthCorrelation(?float oneMonthCorrelation): void |
| `oneYearCorrelation` | `?float` | Optional | 1-year price correlation | getOneYearCorrelation(): ?float | setOneYearCorrelation(?float oneYearCorrelation): void |
| `sixMonthCorrelation` | `?float` | Optional | 6-month price correlation | getSixMonthCorrelation(): ?float | setSixMonthCorrelation(?float sixMonthCorrelation): void |
| `threeMonthCorrelation` | `?float` | Optional | 3-month price correlation | getThreeMonthCorrelation(): ?float | setThreeMonthCorrelation(?float threeMonthCorrelation): void |
| `twoWeekCorrelation` | `?float` | Optional | 2-week price correlation | getTwoWeekCorrelation(): ?float | setTwoWeekCorrelation(?float twoWeekCorrelation): void |
| `twoYearCorrelation` | `?float` | Optional | 2-year price correlation | getTwoYearCorrelation(): ?float | setTwoYearCorrelation(?float twoYearCorrelation): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\KeyCustomersSuppliersBuilder;
use FinnhubApiLib\ApiHelper;

$keyCustomersSuppliers = KeyCustomersSuppliersBuilder::init()
    ->symbol('symbol0')
    ->name('name8')
    ->country('country2')
    ->industry('industry8')
    ->customer(false)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

