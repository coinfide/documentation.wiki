# Object list

* [Account](#account)
* [Address](#address)
* [AffiliateInfo](#affiliateinfo)
* [ErrorData](#errordata)
* [Order](#order)
* [OrderItem](#orderitem)
* [OrderList](#orderlist)
* [OrderShort](#ordershort)
* [Phone](#phone)
* [Tax](#tax)
* [Transaction](#transaction)
* [WrappedOrder](#wrappedorder)


## Account

Account represents Buyer, Seller or any other person involved in payment process

| Parameter                    | Required | Type                | Description                    |
|------------------------------|:--------:|---------------------|--------------------------------|
| email                        | *        | String(255)         | Email                          |
| phone                        |          | [Phone](#phone)     | Phone                          |
| externalUid                  |          | String(50)          | Account UID in external system |
| name                         | -/*      | String(50)          | Name                           |
| surname                      | -/*      | String(50)          | Surname                        |
| birthDate                    |          | String(50)          | Birth date, format yyyyMMddHHmmss |
| language                     |          | String(2)           | ISO language code              |
| address                      |          | [Address](#address) | Address                        |
| website                      |          | String(2048)        | Website                        |
| taxpayerIdentificationNumber |          | String(255)         | Taxpayer identification number |
| additionalInfo               |          | String(5000)        | Additional information         |

### JSON example

```json
{
  "email": "merchant@coinfide.com",
  "phone": {
    "countryCode": "371",
    "number": "20000000"
  },
  "address": {
    "countryCode": "LV",
    "city": "Riga",
    "firstAddressLine": "Duntes 4",
    "secondAddressLine": "Office 403",
    "state": "Rigas",
    "postalCode": "LV-2020"
  },
  "website": "http://www.example.com",
  "taxpayerIdentificationNumber": "TAX83642",
  "additionalInfo": "Additional information for buyer"
}
```
## Address

| Parameter         | Required | Type        | Description         |
|-------------------|:--------:|-------------|---------------------|
| countryCode       | *        | String(2)   | ISO country code    |
| city              | *        | String(50)  | City                |
| firstAddressLine  | *        | String(60)  | First address line  |
| secondAddressLine |          | String(60)  | Second address line |
| state             |          | String(50)  | State               |
| postalCode        | *        | String(10)  | Postal code         |

### JSON example

```json
{
  "countryCode": "LV",
  "city": "Riga",
  "firstAddressLine": "Duntes 4",
  "secondAddressLine": "Office 403",
  "state": "Rigas",
  "postalCode": "LV-2020"
}
```

## AffiliateInfo

| Parameter        | Required | Type        | Description         |
|------------------|:--------:|-------------|---------------------|
| affiliateId      | *        | String(50)  | Affiliate ID        |
| campaignId       | *        | String(50)  | Campaign ID         |
| bannerId         | *        | String(50)  | Banner ID           |
| customParameters |          | String(255) | Custom parameters   |

### JSON example

```json
{
  "affiliateId": "AF4",
  "campaignId": "C539",
  "bannerId": "BRT13",
  "customParameters": "tr=24&hd=3"
}
```

## ErrorData

| Parameter    | Required | Type        | Description   |
|--------------|:--------:|-------------|---------------|
| errorCode    | *        | Integer     | Error code    |
| errorMessage | *        | String      | Error message |

### JSON example

```json
{
  "errorCode": 1000,
  "errorMessage": "Unknown error"
}
```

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

### JSON example

```json
{
  "seller": {
    "email": "merchant@coinfide.com",
    "phone": {
      "countryCode": "371",
      "number": "20000000"
    },
    "address": {
      "countryCode": "LV",
      "city": "Riga",
      "firstAddressLine": "Duntes 4",
      "secondAddressLine": "Office 403",
      "state": "Rigas",
      "postalCode": "LV-2020"
    },
    "website": "http://www.example.com",
    "taxpayerIdentificationNumber": "TAX83642",
    "additionalInfo": "Additional information for buyer"
  },
  "buyer": {
    "email": "buyer@coinfide.com",
    "phone": {
      "countryCode": "371",
      "number": "21111111"
    },
    "name": "Anna",
    "surname": "Borg",
    "language": "en",
    "address": {
      "countryCode": "LV",
      "city": "Riga",
      "firstAddressLine": "Brivibas 1/2",
      "secondAddressLine": "Office 404",
      "state": "Rigas",
      "postalCode": "LV-1010"
    }
  },
  "currencyCode": "EUR",
  "discountAmount": 0.00,
  "discountPercent": 0.00,
  "amountTotal": 110.00,
  "issueDate": "20151001184000",
  "dueDate": "20171201184000",
  "externalOrderId": "TSPV000001",
  "reference": "REF582764",
  "note": "Some note here",
  "terms": "Terms and conditions",
  "provisionChannel": "123456",
  "affiliateInfo": {
    "affiliateId": "AF4",
    "campaignId": "C539",
    "bannerId": "BRT13",
    "customParameters": "tr=24&hd=3"
  },
  "acceptPaymentsIfOrderExpired": true,
  "taxBeforeDiscount": true,
  "taxInclusive": true,
  "successUrl": "http://seller.success.url",
  "failUrl": "http://seller.fail.url",
  "orderItems": [{
    "type": "I",
    "name": "Item1",
    "description": "First item description",
    "priceUnit": 10.00,
    "quantity": 10,
    "discountAmount": 0,
    "discountPercent": 10,
    "tax": {
      "rate": 20.00,
      "name": "Tax 20%"
    }
  }, {
    "type": "S",
    "name": "Shipping with FedEx",
    "priceUnit": 20.00,
    "quantity": 1,
    "tax": {
      "rate": 10.00,
      "name": "Tax 10%"
    }
  }],
  "shippingAddress": {
    "countryCode": "MT",
    "city": "M'scala",
    "firstAddressLine": "Triq Il-Buhagiar",
    "secondAddressLine": "Fl.2, Hortana Court",
    "state": "South",
    "postalCode": "MSK2100"
  }
}
```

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

### JSON example

```json
{
  "type": "I",
  "name": "Item1",
  "description": "First item description",
  "priceUnit": 10.00,
  "quantity": 10,
  "discountAmount": 0,
  "discountPercent": 10,
  "tax": {
    "rate": 20.00,
    "name": "Tax 20%"
  }
}
```

### Possible item types

| Code | Type     |
|:----:|----------|
| I    | Item     |
| S    | Shipping |

## OrderList

| Parameter       | Required | Type             | Description      |
|-----------------|:--------:|------------------|------------------|
| orderList       | *        |[Order](#order)[] | Orders           |

## OrderShort

| Parameter         | Required | Type                | Description                             |
|-------------------|:--------:|---------------------|-----------------------------------------|
| externalOrderId   |          | String              | Order ID in external system             |
| uid               |          | String(36)          | Order UID in Coinfide platform          |
| status            |          | String(2)           | Order status, see [possible order statuses](#possible-order-statuses) |
| seller            | *        | [Account](#account) | Order seller object                     |
| buyer             | *        | [Account](#account) | Order buyer object                      |
| amountTotal       |          | BigDecimal(14,2)    | Order total amount. If received, it will be validated against calculated order total |
| currencyCode      | *        | String(3)           | ISO currency code                       |
| status            | *        | String(2)           | Order status                            |
| testOrder         |          | Boolean             | Is this s test order?                   |
| merchantUrl       |          | String              | Merchant URL                            |
| transactions      | *        | [Transaction](#transaction)[] | Effective order transaction   |

## Parameter

| Parameter | Required | Type   | Description     |
|-----------|:--------:|--------|-----------------|
| name      | *        | String | Parameter name  |
| value     | *        | String | Parameter value |

### JSON example

```json
{
  "name": "cardholder",
  "value": "John Doe"
}
```

## Phone 

Pass countryCode + number together or fullNumber alone.

| Parameter   | Required | Type       | Description                    |
|-------------|:--------:|------------|--------------------------------|
| countryCode | */-      | String(3)  | Phone country code             |
| number      | */-      | String(25) | Phone number                   |
| fullNumber  | -/*      | String(35) | Phone number with country code |

### JSON example

```json
{
  "countryCode": "371",
  "number": "21111111"
}
```

## Tax

| Parameter | Required | Type             | Description             |
|-----------|:--------:|------------------|-------------------------|
| name      | *        | String(255)      | Tax name                |
| rate      | *        | BigDecimal(3,3)  | Tax rate, max value 100 |

### JSON example

```json
{
  "rate": 20.00,
  "name": "Tax 20%"
}
```

## Transaction 

| Parameter         | Required | Type                      | Description                          |
|-------------------|:--------:|---------------------------|--------------------------------------|
| uid               | *        | String(10)                | Transaction UID in Coinfide platform |
| type              | *        | String(1)                 | Type, see [transaction types](#transaction-types)                     |
| action            | *        | String(2)                 | Actions, see [transaction actions](#transaction-actions) |
| status            | *        | String(1)                 | Status, see [transaction status codes](#transaction-status-codes) |
| amount            | *        | BigDecimal(14,2)          | Transaction amount                   |
| paymentMethodCode |          | String(100)               | Payment method code                  |
| payer             | *        | [Account](#account)       | Payer object                         |
| parameters        |          | [Parameter](#parameter)[] | Additional parameters                |

### JSON example

```json
{
  "uid": "PCIDZVUYGK",
  "type": "T",
  "action": "PR",
  "status": "S",
  "amount": 15.18,
  "payer": {
    "email": "buyer@coinfide.com"
  }
}
```

### Transaction status codes 

| Code | Status      |
|:----:|-------------|
| S    | Successful  |
| P    | Pending     |
| F    | Failed      |


### Transaction types

| Code | Type                   |
|:----:|------------------------|
| I    | Money In (Deposit)     |
| T    | Transfer               |
| O    | Money Out (Withdrawal) |

### Transaction actions

| Code | Type                          |
|:----:|-------------------------------|
| PR   | Purchase                      |
| RF   | Refund Full                   |
| RP   | Refund Partial                |
| CF   | Chargeback Full               |
| CP   | Chargeback Partial            |
| RD   | Transfer from Rolling Reserve |
| RC   | Transfer to Rolling Reserve   |
| CR   | Correction                    |
| TA   | Fee                           |


## WrappedOrder 

| Parameter         | Required | Type                      | Description  |
|-------------------|:--------:|---------------------------|--------------|
| order             | *        | [Order](#order)           | Order        |
| redirectUrl       | *        | String                    | Redirect URL |