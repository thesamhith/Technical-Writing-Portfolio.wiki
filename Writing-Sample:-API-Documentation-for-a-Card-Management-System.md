## API Overview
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