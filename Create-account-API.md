# WIP!

# Endpoints 
***
## Create paid account request
```
POST /psk/account?access_token=[partner's access token]
```
All data transfers conform to **HTTP/1.1**, and all endpoints require **HTTPS**. 

# Create account request parameters 
Parameters are passed in request body in `application/x-www-form-urlencoded` format (key/value pairs separated by `&` symbol)
***
| Name | Description |
|---|---|
| `firstName` |  |
| `lastName` |  |
| `email` |  |
| `password` |  |
| `gender` | `m` - male, `f` - female, `u` - unknown |
| `birhdayMonth` |  |
| `birhdayDay` |  |
| `birhdayYear` |  |
| `postcode` | US or Canadian postal code.   |
| `billingPlanId` | Billing plan identifier |
| `creaditCardNumber` | Credit card number. Numbers only, no dashes or spaces. Only Visa, Mastercard, Discover and American Express are supported. |
| `creditCardExpirationMonth` | Credit card expiration year in `MM` format |
| `creditCardExpirationYear` | Credit card expiration year in `YYYY` format |
| `creaditCardSecurityCode` | The CVV Number ("Card Verification Value") on  credit card or debit card is a 3 digit number on VISA, MasterCard and Discover branded credit and debit cards. On American Express branded credit or debit card it is a 4 digit numeric code. |
| `dryRun` | Optional boolean flag. If `dryRun=true` is passed in the request, a new account won't be created. However all input parameters will be validated. |


# Response
***
Response contains account creation status in JSON format.

Create account result attributes:

| Name | Description |
|---|---|
| `success` | Boolean success flag |
| `errors` | Array of error codes if account creation request was failed |

## Error codes
| Name | Description |
|---|---|
| `account.first.name.empty` | First name is empty. |
| `account.last.name.empty` | Last name is empty. |
| `account.gender.empty` | Gender is empty. |
| `account.email.empty` | Email address is empty |
| `account.email.invalid` |  Email address format is invalid. |
| `account.password.empty` | Password is empty. |
| `account.password.too.short` | Password is too short. Minimum size is 5 symbols. |
| `account.dob.month.empty` | DOB month is empty. |
| `account.dob.month.invalid` | DOB month should be in 1-12 range. |
| `account.dob.day.empty` | DOB day is empty. |
| `account.dob.day.invalid` | DOB day should be in 1-31 range. |
| `account.dob.year.empty` | DOB year is empty. |
| `account.dob.year.invalid` | DOB year is less than 1900 or greater than current year. |
| `account.age.invalid` | Calculated user's age is less than 18. |
| `account.postcode.empty` | Postal code is empty. |
| `account.postcode.invalid` | Postal code is invalid: neither `ZIP5` US ZIP code nor Canadian postal code (`A1A 1A1` format. |
| `account.billing.plan.id.empty` | Billing plan id is empty.|
| `account.billing.plan.id.invalid` | Billing plan id is invalid. |
| `account.credit.card.number..empty` | Credit cart number is empty. |
| `account.credit.card.number.invalid` | Credit cart number is invalid. |
| `account.credit.card.number.not.supported` | Credit cart type is not supported. Only Visa, Mastercard, Discover and American Express are accepted. |
| `account.credit.card.security.code.empty | Credit cart security code is empty. |
| `account.credit.card.security.code` | Credit cart security code is invalid. |
| `account.credit.card.security.code` | Credit cart security code is invalid. |
| `account.credit.card.expiration.month.empty` | Credit cart expiration month is invalid. |
| `account.credit.card.expiration.month.invalid` | Credit cart expiration month is invalid. |
| `account.credit.card.expiration.year.empty` | Credit cart expiration year is invalid. |
| `account.credit.card.expiration.year.invalid` | Credit cart expiration year is invalid. |
| `account.credit.card.expired` | Credit cart is expired. |
| `account.credit.card.expiration.invalid` | Credit cart expiration date is invalid. |












