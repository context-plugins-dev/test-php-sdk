
# Visa Application

*This model accepts additional fields of type array.*

## Structure

`VisaApplication`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `year` | `?int` | Optional | Year. | getYear(): ?int | setYear(?int year): void |
| `quarter` | `?int` | Optional | Quarter. | getQuarter(): ?int | setQuarter(?int quarter): void |
| `symbol` | `?string` | Optional | Symbol. | getSymbol(): ?string | setSymbol(?string symbol): void |
| `caseNumber` | `?string` | Optional | Case number. | getCaseNumber(): ?string | setCaseNumber(?string caseNumber): void |
| `caseStatus` | `?string` | Optional | Case status. | getCaseStatus(): ?string | setCaseStatus(?string caseStatus): void |
| `receivedDate` | `?string` | Optional | Received date. | getReceivedDate(): ?string | setReceivedDate(?string receivedDate): void |
| `visaClass` | `?string` | Optional | Visa class. | getVisaClass(): ?string | setVisaClass(?string visaClass): void |
| `jobTitle` | `?string` | Optional | Job Title. | getJobTitle(): ?string | setJobTitle(?string jobTitle): void |
| `socCode` | `?string` | Optional | SOC Code. A list of SOC code can be found <a href="https://www.bls.gov/oes/current/oes_stru.htm" target="_blank">here</a>. | getSocCode(): ?string | setSocCode(?string socCode): void |
| `fullTimePosition` | `?string` | Optional | Full-time position flag. | getFullTimePosition(): ?string | setFullTimePosition(?string fullTimePosition): void |
| `beginDate` | `?string` | Optional | Job's start date. | getBeginDate(): ?string | setBeginDate(?string beginDate): void |
| `endDate` | `?string` | Optional | Job's end date. | getEndDate(): ?string | setEndDate(?string endDate): void |
| `employerName` | `?string` | Optional | Company's name. | getEmployerName(): ?string | setEmployerName(?string employerName): void |
| `worksiteAddress` | `?string` | Optional | Worksite address. | getWorksiteAddress(): ?string | setWorksiteAddress(?string worksiteAddress): void |
| `worksiteCity` | `?string` | Optional | Worksite city. | getWorksiteCity(): ?string | setWorksiteCity(?string worksiteCity): void |
| `worksiteCounty` | `?string` | Optional | Worksite county. | getWorksiteCounty(): ?string | setWorksiteCounty(?string worksiteCounty): void |
| `worksiteState` | `?string` | Optional | Worksite state. | getWorksiteState(): ?string | setWorksiteState(?string worksiteState): void |
| `worksitePostalCode` | `?string` | Optional | Worksite postal code. | getWorksitePostalCode(): ?string | setWorksitePostalCode(?string worksitePostalCode): void |
| `wageRangeFrom` | `?float` | Optional | Wage range from. | getWageRangeFrom(): ?float | setWageRangeFrom(?float wageRangeFrom): void |
| `wageRangeTo` | `?float` | Optional | Wage range to. | getWageRangeTo(): ?float | setWageRangeTo(?float wageRangeTo): void |
| `wageUnitOfPay` | `?string` | Optional | Wage unit of pay. | getWageUnitOfPay(): ?string | setWageUnitOfPay(?string wageUnitOfPay): void |
| `wageLevel` | `?string` | Optional | Wage level. | getWageLevel(): ?string | setWageLevel(?string wageLevel): void |
| `h1BDependent` | `?string` | Optional | H1B dependent flag. | getH1BDependent(): ?string | setH1BDependent(?string h1BDependent): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use FinnhubApiLib\Models\Builders\VisaApplicationBuilder;
use FinnhubApiLib\ApiHelper;

$visaApplication = VisaApplicationBuilder::init()
    ->year(12)
    ->quarter(92)
    ->symbol('symbol8')
    ->caseNumber('caseNumber2')
    ->caseStatus('caseStatus2')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

