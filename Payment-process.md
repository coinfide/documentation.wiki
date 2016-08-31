Here you can find a brief description of payment process in Coinfide platform:

![](https://raw.githubusercontent.com/coinfide/documentation/master/image.png)

Payment processing workflow:

1.  Merchant’s eShop shows cart page to the customer;
1. Customer asks for checkout;
1. eShop calls [Get Token](API-methods#get-token-authtoken) service on Coinfide platform, providing API Username and Password;
1. Coinfide platform authenticates and authorizes API user and returns Access Token in response;
1. eShop calls [Create Order](API-methods#create-order-ordercreate) service on Coinfide platform, providing order data;
1. Coinfide platform processes and saves order data and provides Order UID, Data
and Redirect URL to eShop;
1. eShop performs redirect to Payment Page on Coinfide platform;
1. Customer enters Full Bank Card Data and presses Pay button;
1. Payment Page submits encrypted payment to Coinfide platform, Coinfide platform finds order data and creates payment transactions;
1. Coinfide platform calls Authorize service on external PSP providing Full Bank Card Data and payment data;
1. External PSP processes payment;
1. And returns success or fail response; success response is a POST request that can be validated the same way as [Callback processing](Callback-processing);
1. Coinfide platform updates payment transactions and performs internal logic and redirects to Success or Fail page;
1. On payment status update external PSP sends callback to Coinfide platform;
1. Coinfide platform updates transaction and sends [Callback](Callback-processing) to Merchant’s eShop.

Upon redirection to Payment from, the following parameters may be passed:

| Parameter         | Values             | Explanation                          |
|-------------------|--------------------|--------------------------------------|
| t                 | default/iframe     | Form integration type                |
| f                 |                    | formUid if you are using custom form |
| language          | en/ru/lv           | Desired interface language           |