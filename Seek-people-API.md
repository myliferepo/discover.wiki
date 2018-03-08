# Endpoints 
***
## Sandbox environment
```
https://papi-stage1.mylife.com/pdiscover.v1/psk/seek/person?[search request parameters]&access_token=[partner's access token]
```
## Production environment
```
https://papi.mylife.com/pdiscover.v1/psk/seek/person?[search request parameters]&access_token=[partner's access token]
```
All data transfers conform to **HTTP/1.1**, and all endpoints require **HTTPS**. 

# Access token 
***

Access tokens allow your app to access the API. They allow us to identify your app and track API usage. Each time you access an endpoint, your request must include one.

Demo access token: `49021e26-44db-43cd-a6ba-7b33e313f217`

# Search request parameters 
***
Only first name and last name are required. Age, location, email and phone are used to refine search results. Provider's account identifiers are uses for tracking purposes.

| Name | Description |
|---|---|
| `firstName` | person's first name **(required)** |
| `lastName` | person's last name **(required)** |
| `age` | approximate age |
| `location` | last known location: "city, state" combination or ZIP code) |
| `email` | email address |
| `phone` | 10 digits phone numbers (no dashes) |
| `pid` | provider's account identifier for a person who is performing search (_searcher_) |
| `spid` | provider's account identifier for a person who have been searched (_searchee_) |
| `fields` | list of fieds |

# Fields 
***
When you query a seek endpoint it will return a default set of fields: `pid`, `cid`, `firstName`, `lastName`, `score`. You can specify which fields you want returned by using the `fields` parameter and listing each field in comma-separated list. This will override the defaults and return only the fields you specify, and the IDs (`pid` and `cid`) of the person.


| Field name | Description |
|---|---|
| `cid` and `pid` | internal person's identifiers. `cid` is always returned;  `pid` is optional |
| `firstName` | First name |
| `lastName` | Last name |
| `fullName` | Person's full name |
| `age` | Person's age |
| `location` | 'City, state' Location |
| `zip` | ZIP for location |
| `score` | Reputation score |
| `negativeEntriesCount` | Potentially negative background report entities. |
| `seenByCount` | Searches for person's background reports performed by others. |
| `exposingSitesCount` | Count for web sites exposing personal info. |

# Search result data structure
***
The response contains the list of persons formatted using JSON:
````









