For technical details on calling the API, please consult the [General approach](General-approach) section.

Each call will return [ErrorData](API-objects#errordata) object or result described in the tables below.

Coinfide platform supports the following methods:

* [Get token](#get-token-authtoken)
* [Create order](#create-order-ordercreate)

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

| Parameter    | Required | Type    | Description                                    |
|--------------|:--------:|---------|------------------------------------------------|
| success      | *        | Integer | Success indication, 1 or 0                     |
| errorData    | *        | String  | Present only on failure                        |
| accessToken  | *        | String  | Access token                                   |
| refreshToken | *        | String  | Refresh token to use in token refresh requests |
| expiresIn    | *        | String  | Token lifetime, default 3600                   |

# Create order, ```/order/create```

## Order request

| Parameter | Required | Type                       | Description       |
|-----------|:--------:|----------------------------|-------------------|
| order     | *        | [Order](API-objects#order) | Order information |