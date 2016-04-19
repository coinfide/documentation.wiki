# Environments and endpoints

Two environments are available - ```demo``` and ```prod```. Both have different API endpoints - ```http://demo-api.enauda.com/paymentapi/``` and ```https://paymentapi.enauda.com/paymentapi/``` accordingly. As the production environment is not available to everyone (requests are limited by IP), please start integration on demo environment (registration available on http://demo-dashboard.enauda.com/).

# Registration and payment process

First, register and confirm your e-mail on the demo dashboard (http://demo-dashboard.enauda.com/). The account you have just created is yet unable to process production transactions, but shortly after the e-mail confirmation test accounts will be created and e-mailed to you (make sure to use valid e-mail and check your spam folder).

These test accounts (with e-mails in form of test-merchant-XXXX@enauda.com) can process transactions, but only in ```TS1``` virtual currency - be sure to use it in development. Login to dashboard, navigate to "Profile" &rarr; "Business details" &rarr; "API access", and create API user, password and secret to user throughout API calls.

After completing the integration process and confirming your legal entity, repeat the registartion on https://dashboard.coinfide.com/ and start using Coinfide services.