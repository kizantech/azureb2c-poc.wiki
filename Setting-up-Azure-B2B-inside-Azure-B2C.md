## Setting up the Azure B2B App Registration
* Inside your normal corporate Azure portal, navigate to your Azure Entra Directory page
* Go to `App registrations` in the left nav.
* Select the `New registration` button to create a new app registration
* Name the B2B app with a user friendly name.
* Select `Accounts in any organization directory, and personal Microsoft accounts` - this is required for the app to work with Azure B2C
* Copy your `Application (Client) ID`, and note it somewhere for further use.
* Go to the Authentication page. Now we need to add a redirect URI for the `Web` platform. The URI should be set to `https://login.microsoftonline.com/te/{b2ctenant}.onmicrosoft.com/oauth2/authresp` where `{b2ctenant}` should be replaced with your b2c tenant name.
* Select `Certificates & secrets`, create a new Client secret and set the expiration for your policy. Copy the Secret and note it for later.

## Configure the OIDC Connection in Azure B2C
* Navigate to your Azure B2C portal
* Go to the `Identity providers` page in the settings
* Click `New OpenId Connect provider` button at the top of the page.
* Fill out the settings, any specific values are as follows: (if not noted, the value can be anything that you want)

| Setting Name | Setting Value |
|-------|-------|
| Metadata Url | `https://login.microsoftonline.com/{b2btenant}.onmicrosoft.com/.well-known/openid-configuration` |
| Client Id | B2B Client Id |
| Client Secret | B2B Client Secret |
| Scope | openid |
| Response Type | code |
| Response Mode | form_post |
| User ID | oid |
| Display name | name |
| Given name | given_name |
| Surname | family_name |
| Email | unique_name |