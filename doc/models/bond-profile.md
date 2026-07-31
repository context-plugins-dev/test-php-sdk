
# Bond Profile

*This model accepts additional fields of type array.*

## Structure

`BondProfile`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `isin` | `?string` | Optional | ISIN. | getIsin(): ?string | setIsin(?string isin): void |
| `cusip` | `?string` | Optional | Cusip. | getCusip(): ?string | setCusip(?string cusip): void |
| `figi` | `?string` | Optional | FIGI. | getFigi(): ?string | setFigi(?string figi): void |
| `coupon` | `?float` | Optional | Coupon. | getCoupon(): ?float | setCoupon(?float coupon): void |
| `maturityDate` | `?string` | Optional | Period. | getMaturityDate(): ?string | setMaturityDate(?string maturityDate): void |
| `offeringPrice` | `?float` | Optional | Offering price. | getOfferingPrice(): ?float | setOfferingPrice(?float offeringPrice): void |
| `issueDate` | `?string` | Optional | Issue date. | getIssueDate(): ?string | setIssueDate(?string issueDate): void |
| `bondType` | `?string` | Optional | Bond type. | getBondType(): ?string | setBondType(?string bondType): void |
| `debtType` | `?string` | Optional | Bond type. | getDebtType(): ?string | setDebtType(?string debtType): void |
| `industryGroup` | `?string` | Optional | Industry. | getIndustryGroup(): ?string | setIndustryGroup(?string industryGroup): void |
| `industrySubGroup` | `?string` | Optional | Sub-Industry. | getIndustrySubGroup(): ?string | setIndustrySubGroup(?string industrySubGroup): void |
| `asset` | `?string` | Optional | Asset. | getAsset(): ?string | setAsset(?string asset): void |
| `assetType` | `?string` | Optional | Asset. | getAssetType(): ?string | setAssetType(?string assetType): void |
| `datedDate` | `?string` | Optional | Dated date. | getDatedDate(): ?string | setDatedDate(?string datedDate): void |
| `firstCouponDate` | `?string` | Optional | First coupon date. | getFirstCouponDate(): ?string | setFirstCouponDate(?string firstCouponDate): void |
| `originalOffering` | `?float` | Optional | Offering amount. | getOriginalOffering(): ?float | setOriginalOffering(?float originalOffering): void |
| `amountOutstanding` | `?float` | Optional | Outstanding amount. | getAmountOutstanding(): ?float | setAmountOutstanding(?float amountOutstanding): void |
| `paymentFrequency` | `?string` | Optional | Payment frequency. | getPaymentFrequency(): ?string | setPaymentFrequency(?string paymentFrequency): void |
| `securityLevel` | `?string` | Optional | Security level. | getSecurityLevel(): ?string | setSecurityLevel(?string securityLevel): void |
| `callable` | `?bool` | Optional | Callable. | getCallable(): ?bool | setCallable(?bool callable): void |
| `couponType` | `?string` | Optional | Coupon type. | getCouponType(): ?string | setCouponType(?string couponType): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\BondProfileBuilder;
use FinnhubApiLib\ApiHelper;

$bondProfile = BondProfileBuilder::init()
    ->isin('isin8')
    ->cusip('cusip0')
    ->figi('figi4')
    ->coupon(143.12)
    ->maturityDate('maturityDate2')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

