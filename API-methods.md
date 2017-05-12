For technical details on calling the API, please consult the [General approach](General-approach) section.

Each call will return [ErrorData](API-objects#errordata) object or result described in the tables below.

Coinfide platform supports the following methods:

* [Get token](#get-token-authtoken)
* [Create order](#create-order-ordercreate)
* [Refund order](#refund-order-orderrefund)
* [Get order list](#get-order-list-orderlist)
* [Get order details](#get-order-details-orderdetails)
* [Set order status](#set-order-status-orderstatus)

# Get token, ```/auth/token```

There are two types of calls, one creates new token (other tokens are not invalidated), or refreshes already existing token.

## New token request

| Parameter | Required | Type        | Description           |
|-----------|:--------:|-------------|-----------------------|
| username  | *        | String(150) | Merchant API username |
| password  | *        | String(50)  | Merchant API password |


## Refresh token request

| Parameter     | Required | Type       | Description                     |
|---------------|:--------:|------------|---------------------------------|
| refreshToken  | *        | String(50) | Refresh token of existing token |

## Response

| Parameter    | Required | Type       | Description                                    |
|--------------|:--------:|------------|------------------------------------------------|
| errorData    | *        | (API-objects#errordata) | Present only on failure           |
| accessToken  | *        | String(50) | Access token                                   |
| expiresIn    | *        | Integer    | Access token lifetime, default 3600            |
| refreshToken | *        | String(50) | Refresh token to use in token refresh requests |


# Create order, ```/order/create```

Posts and order to Coinfide system. Payment form URL is returned.

## Order request

| Parameter | Required | Type                       | Description       |
|-----------|:--------:|----------------------------|-------------------|
| order     | *        | [Order](API-objects#order) | Order information |

## Response

| Parameter   | Required | Type   | Description                                                |
|-------------|:--------:|--------|------------------------------------------------------------|
| errorData   |          | [ErrorData](API-objects#errordata) | Present only on failure        |
| order       |          | [Order](API-objects#order) | Order object                      |
| redirectUrl |          | String | URL of a payment form, user must be redirected to this url |

# Refund order, ```/order/refund```

Refunds an order, fully or partially.

## Refund request

| Parameter | Required | Type             | Description                    |
|-----------|:--------:|------------------|--------------------------------|
| uid       | *        | String(36)       | Order UID in Coinfide platform |
| amount    | *        | BigDecimal(14,2) | Refund amount                  |
| comment   |          | String(255)      | Additional comment             |

## Response

| Parameter   | Required | Type   | Description                                                |
|-------------|:--------:|--------|------------------------------------------------------------|
| errorData   |          | [ErrorData](API-objects#errordata) | Present only on failure        |
| order       |          | [Order](API-objects#order) | Order object                           |

# Get order list, ```/order/list```

Gets a list of orders between provided dates

## Order list request

| Parameter | Required | Type             | Description                         |
|-----------|:--------:|------------------|-------------------------------------|
| dateFrom  | *        | String(14)       | From date, in format YYYYMMDDHHmmss |
| dateTo    | *        | String(14)       | To date, in format YYYYMMDDHHmmss   |

## Response

| Parameter   | Required | Type   | Description                                                |
|-------------|:--------:|--------|------------------------------------------------------------|
| errorData   |          | [ErrorData](API-objects#errordata) | Present only on failure        |
| orderList   | *        | [Order](API-objects#orderlist)     | List of orders                 |

# Get order details, ```/order/details```

Retrieves order details. Only uid OR externalOrderId must be present!

## Order details request

| Parameter          | Required | Type             | Description                         |
|--------------------|:--------:|------------------|-------------------------------------|
| uid                | *        | String(36)       | Order UID (Coinfide ID)             |
| externalOrderId    | *        | String           | External order id (from Merchant)   |

## Response

| Parameter   | Required | Type   | Description                                                |
|-------------|:--------:|--------|------------------------------------------------------------|
| errorData   |          | [ErrorData](API-objects#errordata) | Present only on failure        |
| orderList   | *        | [OrderList](API-objects#orderlist) | List of orders                 |


# Set order status, ```/order/status```

Changes order status, see [possible order statuses](API-objects#possible-order-statuses)

## Order status request

| Parameter | Required | Type             | Description             |
|-----------|:--------:|------------------|-------------------------|
| uid       | *        | String(36)       | Order UID (Coinfide ID) |
| status    | *        | String(2)        | New order status        |

## Response

| Parameter   | Required | Type   | Description                                                |
|-------------|:--------:|--------|------------------------------------------------------------|
| errorData   |          | [ErrorData](API-objects#errordata) | Present only on failure        |
| order       |          | [Order](API-objects#order) | Order object                           |