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

# Register Identity Experience Framework applications
Azure AD B2C requires you to register two applications that it uses to sign up and sign in users with local accounts: IdentityExperienceFramework, a web API, and ProxyIdentityExperienceFramework, a native app with delegated permission to the IdentityExperienceFramework app. Your users can sign up with an email address or username and a password to access applications registered to your tenant, which creates a "local account." Local accounts exist only in your Azure AD B2C tenant.

You will need to register these two applications in your Azure AD B2C tenant only once.

## Register the IdentityExperienceFramework application

To register an application in your Azure AD B2C tenant, you can use the **App registrations** experience.

1. Select **App registrations**, and then select **New registration**.
1. For **Name**, enter `IdentityExperienceFramework`.
1. Under **Supported account types**, select **Accounts in this organizational directory only**.
1. Under **Redirect URI**, select **Web**, and then enter `https://your-tenant-name.b2clogin.com/your-tenant-name.onmicrosoft.com`, where `your-tenant-name` is your Azure AD B2C tenant domain name.
1. Under **Permissions**, select the *Grant admin consent to openid and offline_access permissions* check box.
1. Select **Register**.
1. Record the **Application (client) ID** for use in a later step.

Next, expose the API by adding a scope:

1. In the left menu, under **Manage**, select **Expose an API**.
1. Select **Add a scope**, then select **Save and continue** to accept the default application ID URI.
1. Enter the following values to create a scope that allows custom policy execution in your Azure AD B2C tenant:
    * **Scope name**: `user_impersonation`
    * **Admin consent display name**: `Access IdentityExperienceFramework`
    * **Admin consent description**: `Allow the application to access IdentityExperienceFramework on behalf of the signed-in user.`
1. Select **Add scope**

* * *

## Register the ProxyIdentityExperienceFramework application

1. Select **App registrations**, and then select **New registration**.
1. For **Name**, enter `ProxyIdentityExperienceFramework`.
1. Under **Supported account types**, select **Accounts in this organizational directory only**.
1. Under **Redirect URI**, use the drop-down to select **Public client/native (mobile & desktop)**.
1. For **Redirect URI**, enter `myapp://auth`.
1. Under **Permissions**, select the *Grant admin consent to openid and offline_access permissions* check box.
1. Select **Register**.
1. Record the **Application (client) ID** for use in a later step.

Next, specify that the application should be treated as a public client:

1. In the left menu, under **Manage**, select **Authentication**.
1. Under **Advanced settings**, in the **Allow public client flows** section, set **Enable the following mobile and desktop flows** to **Yes**. 
1. Select **Save**.
1. Ensure that **"allowPublicClient": true** is set in the application manifest:
    1. In the left menu, under **Manage**, select **Manifest** to open application manifest.
    1. Find **allowPublicClient** key and ensure its value is set to **true**.

Now, grant permissions to the API scope you exposed earlier in the *IdentityExperienceFramework* registration:

1. In the left menu, under **Manage**, select **API permissions**.
1. Under **Configured permissions**, select **Add a permission**.
1. Select the **APIs my organization uses** tab, then select the **IdentityExperienceFramework** application.
1. Under **Permission**, select the **user_impersonation** scope that you defined earlier.
1. Select **Add permissions**. As directed, wait a few minutes before proceeding to the next step.
1. Select **Grant admin consent for *<your tenant name)>***.
1. Select **Yes**.
1. Select **Refresh**, and then verify that "Granted for ..." appears under **Status** for the scope.

* * *

## Replace the placeholders in TrustFrameworkBase.xml

1. In the `policy/TrustFrameworkBase.xml` file, find the `{TENANT_ID}` and replace this with the Tenant name for your Azure B2C Tenant.
1. Next, find and replace `{auth-api-service-url}` with the URL to your REST API for the AzureB2C.AuthApi project. This should be the full URL ending in `/api/Invitation/Validate`

## Replace the placeholders in TrustFrameworkExtensions.xml

1. Find and replace the `{TENANT_ID}` token with the Tenant name for your Azure B2C tenant as above.
1. Find the `{b2c-extensions-app-clientid}` token and replace this with the Clientid for the `b2c-extensions-app` in the App Registrations page of your B2C tenant.
1. Find the `{b2c-extensions-app-objectid}` token and replace this with the Objectid for the `b2c-extensions-app` in the App Registration page of your B2C tenant.
1. Find the `{enterprise-directory-app-registration-clientid}` and replace this with the ClientId for the Multi-tenant App Registration in your primary tenant.

## Replace the placeholders in both SignUpOrSignin.xml and TrustFrameworkLocalization.xml

1. Find and replace the `{TENANT_ID}` token with the Tenant name for your Azure B2C tenant as above.

_Optional: Update the ProfileEdit.xml and PasswordReset.xml files with the policy flow you want, and replace the Tenant info in there as well._

## Upload the policies

1. Select the **Identity Experience Framework** menu item in your B2C tenant in the Azure portal.
1. Select **Upload custom policy**.
1. In this order, upload the policy files:
    1. *TrustFrameworkBase.xml*
    2. *TrustFrameworkLocalization.xml*
    3. *TrustFrameworkExtensions.xml*
    4. *SignUpOrSignin.xml*

_Optional: Upload the ProfileEdit and PasswordReset xml files at the end here._

As you upload the files, Azure adds the prefix `B2C_1A_` to each.

> [!TIP]
> If your XML editor supports validation, validate the files against the `TrustFrameworkPolicy_0.3.0.0.xsd` XML schema that is located in the root directory of the starter pack. XML schema validation identifies errors before uploading.

## Test the custom policy

1. Under **Custom policies**, select **B2C_1A_signup_signin**.
1. For **Select application** on the overview page of the custom policy, select the web application you wish to test, such as the one named *webapp1*.
1. Make sure that the **Reply URL** is `https://jwt.ms`.
1. Select **Run now**.
1. Sign up using an email address.
1. Select **Run now** again.
1. Sign in with the same account to confirm that you have the correct configuration.
1. Select **Run now** again, and select Facebook to sign in with Facebook and test the custom policy.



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