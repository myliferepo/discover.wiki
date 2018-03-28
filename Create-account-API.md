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
| `postcode` |  |
| `billingPlanId` | Billing plan identifier |
| `creaditCardNumber` |  |
| `creaditCardExpirationMonth` |  |
| `creaditCardExpirationYEar` |  |
| `creaditCardSecurityCode` |  |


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
| `account.first.name.empty` |  |
| `account.last.name.empty` |  |
| `account.gender.empty` |  |
| `account.email.empty` | Email address is empty |
| `account.email.invalid` |  Email address format is invalid |
| `account.password.empty` | Password is empty |
| `account.password.too.short` | Password is too short. Minimum size is 5 symbols. |



