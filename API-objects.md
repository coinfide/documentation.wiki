# Object list

* [Account](#account)
* [Address](#address)
* [AffiliateInfo](#affiliateinfo)
* [Order](#order)
* [OrderItem](#orderitem)
* [Phone](#phone)
* [Tax](#tax)
* [Transaction](#transaction)

## Account

Account represents Buyer, Seller or any other person involved in payment process

| Parameter                    | Required | Type                | Description                    |
|------------------------------|:--------:|---------------------|--------------------------------|
| email                        | *        | String(255)         | Email                          |
| phone                        |          | [Phone](#phone)     | Phone                          |
| externalUid                  |          | String(50)          | Account UID in external system |
| name                         |          | String(255)         | Name                           |
| surname                      |          | String(255)         | Surname                        |
| language                     |          | String(2)           | ISO language code              |
| address                      |          | [Address](#address) | Address                        |
| website                      |          | String(2048)        | Website                        |
| taxpayerIdentificationNumber |          | String(255)         | Taxpayer identification number |
| additionalInfo               |          | String(5000)        | Additional information         |

## Address

| Parameter         | Required | Type        | Description         |
|-------------------|:--------:|-------------|---------------------|
| countryCode       | *        | String(2)   | ISO country code    |
| city              | *        | String(255) | City                |
| firstAddressLine  | *        | String(255) | First address line  |
| secondAddressLine |          | String(255) | Second address line |
| state             |          | String(255) | State               |
| postalCode        |          | String(255) | Postal code         |

## AffiliateInfo

| Parameter        | Required | Type        | Description         |
|------------------|:--------:|-------------|---------------------|
| affiliateId      | *        | String(50)  | Affiliate ID        |
| campaignId       | *        | String(50)  | Campaign ID         |
| bannerId         | *        | String(50)  | Banner ID           |
| customParameters |          | String(255) | Custom parameters   |

## ErrorData

| Parameter    | Required | Type        | Description   |
|--------------|:--------:|-------------|---------------|
| errorCode    | *        | Integer     | Error code    |
| errorMessage | *        | String      | Error message |

## Order

| Parameter         | Required | Type                | Description                             |
|-------------------|:--------:|---------------------|-----------------------------------------|
| uid               |          | String(36)          | Order UID in Coinfide platform          |
| status            |          | String(2)           | Order status, see [possible order statuses](#possible-order-statuses) |
| seller            | *        | [Account](#account) | Order seller object                     |
| buyer             | *        | [Account](#account) | Order buyer object                      |
| currencyCode      | *        | String(3)           | ISO currency code                       |
| discountAmount    |          | BigDecimal(14,2)    | Discount amount                         |
| discountPercent   |          | BigDecimal(14,2)    | Discount in percent (has more priority than discount amount) |
| amountTotal       |          | BigDecimal(14,2)    | ORder total amount. If received, it will be validated against calculated order total |
| issueDate         |          | String(14)          | Order issue date, format yyyyMMddHHmmss |
| dueDate           |          | String(14)          | Order due date, format yyyyMMddHHmmss   |
| externalOrderId   |          | String              | Order ID in external system             |
| reference         |          | String              | Reference                               |
| note              |          | String              | Note                                    |
| terms             |          | String              | Terms                                   |
| provisionChannel  |          | String(6)           | Provision channel                       |
| affiliateInfo     |          | [AffiliateInfo](#affiliateinfo) | Affiliate information       |
| acceptPaymentIfOrderExpired | | Boolean            | Accept payments if order expired        |
| taxBeforeDiscount |          | Boolean             | Calculate taxes before discount         |
| taxInclusive      |          | Boolean             | Amounts are tax inclusive               |
| successUrl        |          | String              | Buyer will be redirected to this URL upon success |
| failUrl           |          | String              | Buyer will be redirected to this URL upon failure |
| orderItems        | *        | [OrderItem](#orderitem)[] | Order items                         |
| shippingAddress   |          | [Address](#address) | Shipping address                        |

### Possible Order statuses

| Status code | Description        |
|:-----------:|--------------------|
| DR          | Draft              |
| DE          | Deleted            |
| SE          | Sent               |
| CA          | Cancelled          |
| PA          | Paid               |
| RF          | Refunded           |
| RP          | Refunded partially |
| MP          | Marked as paid     |
| MR          | Marked as refunded |
| CF          | Chargeback         |
| CP          | Partial chargeback |
| EX          | Expired            |

## OrderItem

| Parameter       | Required | Type             | Description      |
|-----------------|:--------:|------------------|------------------|
| type            | *        | String(1)        | Item type [possible item types](#possible-item-types) |
| name            | *        | String(255)      | Item name        |
| description     |          | String(8000)     | Description      |
| priceUnit       | *        | BigDecimal(14,2) | One item price   |
| quantity        | *        | BigDecimal(14,2) | Quantity         |
| discountAmount  |          | BigDecimal(14,2) | Discount amount  |
| discountPercent |          | BigDecimal(14,2) | Discount percent |
| tax             |          | [Tax](#tax)      | Tax definition   |

### Possible item types

| Code | Type     |
|------|----------|
| I    | Item     |
| S    | Shipping |

## Parameter

| Parameter | Required | Type   | Description     |
|-----------|:--------:|--------|-----------------|
| name      | *        | String | Parameter name  |
| value     | *        | String | Parameter value |

## Phone 

| Parameter   | Required | Type       | Description        |
|-------------|:--------:|------------|--------------------|
| countryCode | *        | String(3)  | Phone country code |
| number      | *        | String(25) | Phone number       |

## Tax

| Parameter | Required | Type             | Description             |
|-----------|:--------:|------------------|-------------------------|
| name      | *        | String(255)      | Tax name                |
| rate      | *        | BigDecimal(3,3)  | Tax rate, max value 100 |

## Transaction 

| Parameter         | Required | Type                      | Description                          |
|-------------------|:--------:|---------------------------|--------------------------------------|
| uid               | *        | String(10)                | Transaction UID in Coinfide platform |
| type              | *        | String(1)                 | Transaction type                     |
| action            | *        | String(2)                 | Transaction action                   |
| status            | *        | String(1)                 | Status, see [transaction status codes](#transaction-status-codes) |
| amount            | *        | BigDecimal(14,2)          | Transaction amount                   |
| paymentMethodCode |          | String(100)               | Payment method code                  |
| payer             | *        | [Account](#account)       | Payer object                         |
| parameters        |          | [Parameter](#parameter)[] | Additional parameters                |

### Transaction status codes 

| Code | Status      |
|------|-------------|
| S    | Successful  |
| P    | Pending     |
| F    | Failed      |