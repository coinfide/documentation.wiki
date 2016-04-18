For technical details on calling the API, please consult the [General approach](../General-approach) section.

Each call will return [ErrorData](../API-objects#ErrorData) object or result described in the tables below.

Coinfide platform supports the following methods:

# Get token, ```/auth/token```

There are two types of calls, one creates new token (other tokens are not invalidated), or refreshes already existing token.

## New token request

| Parameter | Required | Type   | Description           |
|-----------|:--------:|--------|-----------------------|
| username  | *        | String | Merchant API username |
| password  | *        | String | Metchant API password |


## Refresh token request

| Parameter     | Required | Type   | Description                     |
|---------------|:--------:|--------|---------------------------------|
| refreshToken  | *        | String | Refresh token of existing token |

## Response

