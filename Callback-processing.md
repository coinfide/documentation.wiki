# Description

Coinfide platform makes callbacks to merchant-defined URL upon any change in order status. The URL is set in merchant dashboard ("Profile" &rarr; "Business details" &rarr; "API access").

Coinfide expects your callback processor to return "OK" (without quotes). Upon different return value the platform will continue to issue callbacks requests, increasing the delay between them.

# Technical details

Callback is a POST request; raw POST data contains JSON with the following fields:

| Parameter | Required | Type | Description |
|-----------|----------|------|-------------|
| externalOrderId |  | String | Merchant's order ID |
| uid | * | String(36) | Coinfide platform's unique order id |
| seller | * | [Account](API-objects#Account) | Seller information |

# Verification