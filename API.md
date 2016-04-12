# General approach

# Objects

## Account

Account represents Buyer, Seller or any other person involved in payment process

| Parameter                    | Required | Type                | Description                    |
|------------------------------|:--------:|---------------------|--------------------------------|
| email                        | ✅       | String(255)         | Email                          |
| phone                        |          | [Phone](#phone)     | Phone                          |
| externalUid                  |          | String(50)          | Account UID in external system |
| name                         |          | String(255)         | Name                           |
| surname                      |          | String(255)         | Surname                        |
| language                     |          | String(2)           | ISO language code              |
| address                      |          | [Address](#address) | Address                        |
| website                      |          | String(2048)        | Website                        |
| taxpayerIdentificationNumber |          | String(255)         | Taxpayer identification number |
| additionalInfo               |          | String(5000)        | Additional information         |

## Order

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

# Methods

# Callbacks