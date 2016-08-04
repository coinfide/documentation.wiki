# Description

Coinfide platform makes HTTP callbacks to merchant-defined URL upon any change in order status. The URL is set in merchant dashboard ("Profile" &rarr; "Business details" &rarr; "API access").

Coinfide expects your callback processor to return "OK" (without quotes). Upon different return value the platform will continue to issue callbacks requests, increasing the delay between them.

```successUrl``` property of [Order object](API-objects#order) is also a callback URLs, that can also be validated (see below).

# Technical details

Callback is a POST request; raw POST data contains JSON with the following fields:

| Parameter       | Required | Type             | Description                                                |
|-----------------|:--------:|------------------|------------------------------------------------------------|
| externalOrderId |          | String           | Merchant's order ID                                        |
| uid             | *        | String(36)       | Coinfide platform's unique order id                        |
| seller          | *        | [Account](API-objects#account) | Seller information                        |
| buyer           | *        | [Account](API-objects#account) | Buyer information                         |
| amountTotal     | *        | BigDecimal(14,2) | Total computed order amount                                |
| currencyCode    | *        | String(3)        | ISO currency code                                          |
| status          | *        | String(2)        | One of [possible order statuses](API-objects#possible-order-statuses) |
| testOrder       | *        | Boolean          | Indicates whether the order was made using test account () |
| merchantURl     | *        | String           | Callback URL                                               |
| transactions    |          | [Transaction](API-objects#transaction)[] | List of order transactions      |

# Verification

Callback is signed using your Secret ("Profile" &rarr; "Business details" &rarr; "API access"). The signature is passed with ```X-Body-Checksum``` HTTP header, and contains md5 of POST callback body json and your Secret, glued together, so you can use the following code to check if the callback is genuine:

```
if (md5(POST_RAW_BODY + Secret) = headers[X-Body-Checksum]) {
    //the callback is valid, process it
}
```

# Success URL verification

Return request to your ```successUrl``` contains POST data and checksum. It contains the following POST fields:

| Parameter         | Type             | Description                                                |
|-------------------|------------------|------------------------------------------------------------|
| orderUid          | String           | Coinfide order UID                                         |
| orderNumber       | String           | Coinfide order number                                      |
| amountTotal       | BigDecimal(14,2) | Total order amount                                         |
| currencyCode      | String           | 3 letter currency code                                     |
| status            | String(2)        | One of [possible order statuses](API-objects#possible-order-statuses) |
| transactionUid    | String           | Last transaction id                                        |
| paymentMethodCode | String           | Payment method                                             |
| checksum          | String           | Checksum for validation                                    |

To validate the request, please encode all POST fields but checksum as HTTP request, add your secret and compute an md5 hash comparing it with provided checksum:

```
Body = "orderId=" + POST[orderId] +
     "&" + "orderNumber=" + POST[orderNumber] +
     "&" + "amountTotal" .... //combine all POST fields but secret

if (md5(Body + Secret) = POST[checksum]) {
    //the callback is valid, process it
}
```