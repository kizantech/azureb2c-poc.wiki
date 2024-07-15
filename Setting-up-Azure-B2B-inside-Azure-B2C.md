## Add signing and encryption keys for Identity Experience Framework applications
1. Sign in to the [Azure portal](https://portal.azure.com/).
1. If you have access to multiple tenants, select the **Settings** icon in the top menu to switch to your Azure AD B2C tenant from the **Directories + subscriptions** menu.
1. In the Azure portal, search for and select **Azure AD B2C**.
1. On the overview page, under Policies, select **Identity Experience Framework**.
## Create the signing key
1. Select **Policy Keys** and then select **Add**.
1. For **Options**, choose `Generate`.
1. In **Name**, enter `TokenSigningKeyContainer`. The prefix `B2C_1A_` might be added automatically.
1. For **Key type**, select `RSA`.
1. For **Key usage**, select `Signature`.
1. Select **Create**.
## Create the encryption key
1. Select **Policy Keys** and then select **Add**.
1. For **Options**, choose `Generate`.
1. In **Name**, enter `TokenEncryptionKeyContainer`. The prefix `B2C_1A_` might be added automatically.
1. For **Key type**, select `RSA`.
1. For **Key usage**, select `Encryption`.
1. Select **Create**.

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