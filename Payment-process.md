Here you can find a brief description of payment process in Coinfide platform:

![](https://raw.githubusercontent.com/coinfide/documentation/master/image.png)

Payment processing workflow:

# Merchant’s eShop shows cart page to the customer;
# Customer asks for checkout;
# eShop calls [Get Token](API-methods#get-token-gettoken) service on Coinfide platform, providing API Username and Password;
# Coinfide platform authenticates and authorizes API user and returns Access Token in response;
# eShop calls [Create Order](API-methods#create-order-ordercreate) service on Coinfide platform, providing order data;
# Coinfide platform processes and saves order data and provides Order UID, Data
and Redirect URL to eShop;
# eShop performs redirect to Payment Page on Coinfide platform;
# Customer enters Full Bank Card Data and presses Pay button;
# Payment Page submits encrypted payment to Coinfide platform, Coinfide platform finds order data and creates payment transactions;
# Coinfide platform calls Authorize service on external PSP providing Full Bank Card Data and payment data;
# External PSP processes payment;
# And returns success or fail response;
# Coinfide platform updates payment transactions and performs internal logic and redirects to Success or Fail page;
# On payment status update external PSP sends callback to Coinfide platform;
# Coinfide platform updates transaction and sends [Callback](Callback-processing) to Merchant’s eShop.