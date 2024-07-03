## API Overview: Debit/Credit Card Management System
This document aims at enabling users/developers to perform various functions associated with a debit/credit card's lifecycle. The API under the scope of this document, hypothetically, caters to a card management application that can manage the end-to-end lifecycle of EMV and magnetic stripe cards from issuance to closure. Developers/users can use this API to create a variety of products/programs that have these cards at the heart of their applications.

## Accessing the API
To access the API, utilize the following URL: https://cmssample.com/api (dummy URL). To gain full access, registration for an account is required.

## Authentication
Follow the procedure detailed below to gain authorization and authenticate yourself into API:

### Obtaining the API Keys
1. Log into your **CMS Account**.
2. Switch to the **Developer Mode** and select the respective **API folder**.
3. Search for the **API keys** folder.
4. Copy your **Secret key**.

### Creating a New Environment on Postman
1. Log into the **Postman** application.
2. Go to the **Collection** menu and add the **new APIs** to the collection.
3. Create a **Fork** for the added API to make a copy of it.
4. Go to the **Environment** menu and create a new environment.
5. Select the **Variable** and provide input as **"secret_key"**.
6. In the **Current value**, paste the secret API Key, which you copied.
7. Click **Save**.

### Authorization
1. Under the **Collection** menu click on the forked API collection.
2. Under the **Authorization** tab, select the **authorization Type** as **Bearer Token**.
3. In **Token**, type {{ and select the variable name **secret_key** which you created in the environment.
4. Click **Save**. The API setup is now ready to authenticate your API calls.

## Card Management Functions
The following functions can be performed using this API:
1. [Issuing a New Card](https://github.com/thesamhith/Technical-Writing-Portfolio/wiki/Writing-Sample:-API-Documentation-for-a-Card-Management-System#issuing-a-new-card)
2. [Blocking/Unblocking a Card](https://github.com/thesamhith/Technical-Writing-Portfolio/wiki/Writing-Sample:-API-Documentation-for-a-Card-Management-System#blockingunblocking-a-card)
3. [Setting the Card Limit](https://github.com/thesamhith/Technical-Writing-Portfolio/wiki/Writing-Sample:-API-Documentation-for-a-Card-Management-System#setting-the-card-limit)
4. [Reporting a Lost/Stolen Card](https://github.com/thesamhith/Technical-Writing-Portfolio/wiki/Writing-Sample:-API-Documentation-for-a-Card-Management-System#reporting-a-loststolen-card)

### Issuing a New Card
Courtesy of this API, you can send a request to the server to issue a new card to the customer with the card type, limit, and expiry date details.

#### Method Used
The `POST` method can be used to perform this function.

#### Corresponding Endpoint
`{{base_url}}/cards/issue`

#### Request Parameters

| Parameters | Description | Requisite Type | Example Value |
|------------|-------------|----------------|---------------|
| cardId | This is the 6-digit alphanumeric card identification number generated during card issuance | Mandatory | Xyz123 |
| customerID | This is the 9-digit numeric customer identification number | Mandatory | 123456789 |
| cardType | This is the type of the card | Mandatory | Debit/Credit |
| limit | This is the debit/credit card limit | Mandatory | 1000 USD |
| expiryDate | This is the card expiry date | Mandatory | 2025-12-31 |

#### Response Example
`{ 200 OK
"cardId": "ABC123",
"customerId": "123456789",
"cardType": "debit",
"limit": 1000,
"expiryDate": "2025-12-31"
}`

#### Response Codes
| Code | Description |
|------|-------------|
| 200 | Standard response for a successful request |
| 404 | Response indicating an invalid request or an error on the client end |

### Blocking/Unblocking a Card
It's possible, by using this API, to send requests to the server for blocking/unblocking a customer's payment card in order to provision enhanced security and control for them over their card.

#### Method Used
The `PUT` method can be used to perform this function.

#### Corresponding Endpoint
`{{base_url}}/cards/block-unblock`

#### Request Parameters

| Parameters | Description | Requisite Type | Example Value |
|------------|-------------|----------------|---------------|
| cardId | This is the 6-digit alphanumeric card identification number generated during card issuance | Mandatory | Xyz123 |
| customerID | This is the 9-digit numeric customer identification number | Mandatory | 123456789 |
| cardType | This is the type of the card | Mandatory | Debit/Credit |
| limit | This is the debit/credit card limit | Mandatory | 1000 USD |
| expiryDate | This is the card expiry date | Mandatory | 2025-12-31 |

#### Response Example
`{ 200 OK
"cardId": "ABC123",
"customerId": "123456789",
"cardType": "debit",
"blocked": true,
"expiryDate": "2025-12-31"
}`

### Setting the Card Limit
Using this API, you can send a request to the server to update the daily or monthly limit of a customer's debit or credit card.

#### Method Used
The `PUT` method can be used to perform this function.

#### Corresponding Endpoint
`{{base_url}}/cards/set-limits`

#### Request Parameters

| Parameters | Description | Requisite Type | Example Value |
|------------|-------------|----------------|---------------|
| cardId | This is the 6-digit alphanumeric card identification number generated during card issuance | Mandatory | Xyz123 |
| customerID | This is the 9-digit numeric customer identification number | Mandatory | 123456789 |
| cardType | This is the type of the card | Mandatory | Debit/Credit |
| dailyLimit | This is to set or update the daily limit | Mandatory | 100 USD |
| monthlyLimit | This is to set or update the monthly limit | Mandatory | 800 USD |
| expiryDate | This is the card expiry date | Mandatory | 2025-12-31 |

#### Response Example
`{ 200 OK
"cardId": "ABC123",
"customerId": "123456789",
"cardType": "debit",
"dailyLimit": 100,
"monthlyLimit": 800,
"expiryDate": "2025-12-31"
}`

### Reporting a Lost/Stolen Card
You can send a request to the server to report the loss or theft of the customer's debit or credit card using this API.

#### Method Used
The `POST` method can be used to perform this function.

#### Corresponding Endpoint
`{{base_url}}/cards/report-lost-stolen`

#### Request Parameters

| Parameters | Description | Requisite Type | Example Value |
|------------|-------------|----------------|---------------|
| cardId | This is the 6-digit alphanumeric card identification number generated during card issuance | Mandatory | Xyz123 |
| customerID | This is the 9-digit numeric customer identification number | Mandatory | 123456789 |
| cardType | This is the type of the card | Mandatory | Debit/Credit |
| reportType | This is to mention if the card was lost/stolen | Mandatory | Lost/Stolen |
| expiryDate | This is the card expiry date | Mandatory | 2025-12-31 |

#### Response Example
`{ 200 OK
"cardId": "ABC123",
"customerId": "123456789",
"cardType": "debit",
"reportType": "lost",
"expiryDate": "2025-12-31"
}`

[Jump to Top](https://github.com/thesamhith/Technical-Writing-Portfolio/wiki/Writing-Sample:-API-Documentation#api-overview-debitcredit-card-management-system)