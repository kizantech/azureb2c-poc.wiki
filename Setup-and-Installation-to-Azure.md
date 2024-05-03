# Prerequisites & Requirements
* If you do not already have an Azure B2C Tenant setup, follow the instructions from the [Microsoft Docs](https://learn.microsoft.com/en-us/azure/active-directory-b2c/tutorial-create-tenant) to setup your Azure B2C Tenant.
* You will need a user with Global Administrator rights to your Azure Entra tenant, and the Azure B2C Tenant for this setup.
* You will need an Azure Subscription that you have contributor rights to.
* .NET 8 CLI
* Entity Framework Core 8 Tools
* Powershell 7+ recommended, or any other modern terminal, like Microsoft Terminal (Do not use Command Prompt)

_Disclaimer_

_This application was built as a proof of concept for a multi-tenant, single host portal that allows users to utilize Single-Sign-On from any supported Social account, or Azure B2B, to login to a multi-tenant segregated Blazor application. As it is a proof-of-concept, many security best practices are not implemented. Because of this, we do recommend that you use this as a *starting point*, but do not leave this deployed to a production environment as is. Please see the [Microsoft Guidelines](https://learn.microsoft.com/en-us/aspnet/core/security/?view=aspnetcore-8.0) for hardening .NET 8 Blazor and web applications._

## Setting up the Azure B2C Configuration
* Swap over to your Azure B2C tenant using the `Switch Directories` menu
* From the base dashboard, search under resources for "Azure AD B2C", and select the icon (it may also be on your dashboard)

_This is the Azure AD B2C Management dashboard. We will further refer to this as the Azure B2C portal, or dashboard in this walkthru. From here we will be doing all of the configuration needed for the Azure B2C portion of the application._

* Head to the "App Registrations" nav item under the "Manage" section on the left nav

Here we need to create a new app registration. This will be the app registration that is presented to users to authenticate against in your SaaS application. Select the `New Registration` button in the top toolbar.
![image](https://github.com/kizantech/azureb2c-poc/assets/1055990/93d7dc2f-f4ec-48d1-b3f6-0af60453539c)
Here we are going to configure several options. Name the application with a name that makes sense to you and your users. This is the display name that will show up in several pages, so don't use internal code names, prefixes, or anything you wouldn't want your users to see.

Under the `Redirect URI` configuration, select `Single-page application (SPA)` from the drop down. In the URL box, we are going to add your B2C redirect URL for interacting with Azure B2C app flows with social providers: `https://{domain}.b2clogin.com/{domain}.onmicrosoft.com/oauth2/authresp`. Replace the `{domain}` place holders with your Azure B2C domain name.

* Create the App Registration, and then navigate to the `API Permissions` option on the left nav, under the `Manage` section. We need to add a permission and grant it for all users in the directory. 
* Click the `Add a permission` button, and select the `Microsoft Graph` option from the `Microsoft APIs` tab in the nav that appears. 
* Select the `Application permissions` option, and then search for `User.ReadWrite.All`. Ensure the box is checked. 
* Then select the `Delegated Permissions` option, and ensure `offline_access` and `openid` options are checked.
* Select Add Permissions to add these permissions to your app registration.
* Click the `Grant admin consent for {Domain Name}` button to approve and grant these permissions for your application.

Next up, we need to Allow the application to impersonate the user to access the Graph. So head to the `Expose an API` option on the left nav.
* Select `Add` next to the "Application ID URI` at the top of the screen.
* The default option here is fine, you can select Save from the menu that pops up.
* Click `Add a scope` from the page, to add a new scope to the API.
* The scope name is `user_impersonation`, and you should set a consent name and description that matches. This allows Admins to access the IdentityExperienceFramework portion for managing and onboarding users to your SaaS application.

Next up, we need to add several URls to the Authentication section of your B2C app registration. This can be done after you've deployed the application if you have not planned out the URL's you will need. You should have 2 URL's ready for your applications, and we are going to add them to this page.
* Click `Add a platform` and select `Web` from the popup.
* In the Redirect URI's, you want to add the following URL's:
   * URL for the AzureB2C.Blazor app - ie: `https://blazorb2cdemo.azurewebsites.net/signin-oidc`
   * URL for the AzureB2C.AuthApi app - ie: `http://b2cauthdemo.azurewebsites.net/signin-oidc`
* Scroll down and under the `Implicit grant and hybrid flows` header, make sure both the `Access tokens` and `ID tokens` checkboxes are selected. Save the app registration.

Finally we need to configure authentication for your application. Head to the `Certificates & secrets` option on the left nav.
* Click on `New client secret` on the `Client Secrets` tab. _in production environments, we recommend swapping to Certificate authentication. For more information, see [Using Certificates with Microsoft.Identity.Web](https://github.com/AzureAD/microsoft-identity-web/wiki/Using-certificates#using-certificates-with-microsoftidentityweb) for more details and a walkthru!
* Copy the generated secret to a notepad or somewhere temporary and safe on your local machine, you will need it for later steps. Label it `B2C_Client_Secret` as we will refer to it as such in later stages.
* Head to the overview page for your app registration, copy the `Application (client) ID` and place it in the same note, label it `B2C_Client_ID`, as we will refer to this later as well.
* Head back to the App Registrations page, and select the list of "All Applications". Look for an app named "b2c-extensions-app" 
![image](https://github.com/kizantech/azureb2c-poc/assets/1055990/7f90c7da-b471-435d-a30f-b12180aba013)
* Copy the Client Id, and add it to your note, label it `B2C_ExtensionId`, as we'll use it later.

## Configure your Azure SQL Database
* Follow the [Azure Quickstart](https://learn.microsoft.com/en-us/azure/azure-sql/database/single-database-create-quickstart?view=azuresql&tabs=azure-portal) guide to deploy an Azure SQL Database. Size it as small as you wish, as this application is meant for demo purposes only. Recommend using Azure Entra authentication only, but the solution will work with SQL Server accounts as well.
* Ensure your database is accessible from your machine, either thru a VPN, Private Endpoint, or Public IP. Check with your Azure Security team for assistance if you have questions.
* In the `Connection Strings` page, copy the appropriate connection string for your authentication method.
* Open the `appsettings.json` in the `src/AzureB2C.Data.Migrator` project (or using Visual Studio 2022 / Rider, open your user secrets file for the project)
* Paste your connection string in the "ConnectionStrings:IdentityDatabase" connection string setting.
* Open your Terminal of choice, and navigate to the Migrator project folder. It should be in `{solution_root}/src/AzureB2C.Data.Migrator`
* Run `dotnet run -- migrate`

This should setup the database in your Azure SQL database instance that you configured in the appsettings.json / secrets.json file. Once this is complete, you are ready to setup your applications.

## Configuring the Azure Web Apps
* There are 2 webapps that need to be deployed with the solution. Dockerfile builds are available if you have an Azure Container Registry setup for deployment. This documentation will assume you are not using containerized deployments, and will walk through using Visual Studio 2022. For automated deployments using Azure Pipelines, see the [Microsoft Docs](https://learn.microsoft.com/en-us/azure/app-service/deploy-azure-pipelines?tabs=yaml)
* You will need 2 Azure Web App resources. They should be configured as follows:
![image](https://github.com/kizantech/azureb2c-poc/assets/1055990/bad7d686-9e42-4436-b4e6-638272cf3fd2)
* On the Deployment page, you will need to enable "Basic Authentication" to allow for deployment using Visual Studio.
* Once the two web apps are created, deploy them using Visual Studio 2022 by following the instructions available here: [Deploy a web app using Visual Studio 2022](https://learn.microsoft.com/en-us/azure/app-service/quickstart-dotnetcore?tabs=net70&pivots=development-environment-vs) or if you want to use the Azure CLI, you can follow these instructions once you've published to zip using visual studio 2022, to deploy the ZIP file: [Deploy using ZIP](https://learn.microsoft.com/en-us/azure/app-service/deploy-zip?tabs=cli)

## Setup Azure B2C Policies
### Configure User Attributes
Head to the `User attributes` section in the Azure B2C Dashboard. Here we are going to create 3 new attributes, name them `InviteCode`, 'DelegatedUserManagementRole' and `CustomerId` or something similar that makes sense for your use-case. The data type for these should most likely be a `String`, but can be changed to match your use. Enter a description that makes sense as well, as it is used for building the UI for users.

### Configure API Connector
Navigate to the `API Connectors` and select `New API connector`. The display name of the API should be something meaningful, and the endpoint url should be set to: `https://{api_web_app}.azurewebsites.net/api/invitation/validate` where `{api_web_app}` is the name of your API Web App deployed. If you use a custom domain or private link, you'll need to fix the full URI as well. Authentication type can be set to Basic, and the username and password can be set to any value, as the sample API does not validate the values.

### Configure User Sign-in/Sign-up Policy
* Head to the `User Flows` page under the Policies header from the B2C Dashboard.
* Select `New User Flow`
* Select `Sign up and sign in` from the user flow type menu, and `Recommended` from the Version following it.
* Name the flow something unique and useful for future you. Notate this somewhere as `B2C_Signin_Policy` for future configuration use.
* Select the Identity providers you wish to support. Setup your MFA as you wish.
* Under the User Attributes and token claims section, select `Show more...`
* Scroll down and select the following attributes as a minimum: `CustomerId, InviteCode, DelegatedUserManagementRole`. Check both the Collect attribute, and Return claim boxes. You may want to allow users to change their Display Name as well, or collect and return other data for useful means.
* Click `Create` to continue. When the creation is finished, go to the `API connectors` settings page on the flow.
* In the `Before Creating the user` drop down, select your API connector you configured.
![image](https://github.com/kizantech/azureb2c-poc/assets/1055990/6a6a5bb7-3570-43e4-9289-dad782f48854)
* Go to `Customize->Page Layouts` in the settings, and select the `Local account sign up page`
* Set the `Custom Page URI` to `https://{api_web_app}.azurewebsites.net/userAssert.html`.
* Repeat this for the `Social account sign up page` Layout.

## Setup of the App Settings
On the API Web app, go to the Configuration page, and set the following settings:

| Setting Name | Setting Value |
|----|----|
|AzureAdB2C__Instance| https://{b2cdomain}.b2clogin.com/tfp/ |
|AzureAdB2C__ClientId| `B2C_Client_ID` from your notes |
|AzureAdB2C__ClientSecret| `B2C_Client_Secret` from your notes |
|AzureAdB2C__Domain | {b2cdomain}.onmicrosoft.com |
|AzureAdB2C__SignUpSignInPolicyId| Policy ID of the Sign-up / Sign-in Policy you created |
|AzureAdB2C__ResetPasswordPolicyId| * Optional policy id |
|AzureAdB2C__EditProfilePolicyId| * Optional Policy id |
|AzureAdB2C__B2cExtensionsAppClientId| [Extension Client Id] |
|AzureAdB2C__B2cCorsDomain| {b2cdomain}.b2clogin.com |
|ConnectionStrings__IdentityDatabase| Database connection string from above |

On the Blazor Web App, go to the Configuration Page, and set the following settings:
| Setting Name | Setting Value |
|----|----|
|AzureAdB2C__Instance| https://{b2cdomain}.b2clogin.com/tfp/ |
|AzureAdB2C__ClientId| `B2C_Client_ID` from your notes |
|AzureAdB2C__ClientSecret| `B2C_Client_Secret` from your notes |
|AzureAdB2C__Domain | {b2cdomain}.onmicrosoft.com |
|AzureAdB2C__SignUpSignInPolicyId| Policy ID of the Sign-up / Sign-in Policy you created |
|AzureAdB2C__ResetPasswordPolicyId| * Optional policy id |
|AzureAdB2C__EditProfilePolicyId| * Optional Policy id |
|AzureAdB2C__B2cExtensionsAppClientId| `B2C_ExtensionId` from your notes |
|AzureAdB2C__B2cCorsDomain| {b2cdomain}.b2clogin.com |
|ConnectionStrings__IdentityDatabase| Database connection string from above |
|Finbuckle__MultiTenant__Stores__ConfigurationStore__Defaults__ConnectionString| Database connection string from above |
|ClaimSettings__TenantIdClaimType| `extension_CustomerId`, replace the CustomerId value with whatever you named the Attribute |

### Optional: Using Azure Managed Identities for Azure SQL Database Access:
* to enable Azure Managed Identity access, on each web app, turn on the Managed Identity; see: [how to enable managed identity](https://learn.microsoft.com/en-us/azure/app-service/tutorial-connect-msi-sql-database?tabs=cli%2Cefcore%2Cdotnet#enable-managed-identity-on-app)
* Use your favorite SQL client to connect to the database with your admin account used to setup the SQL database earlier. Then run the following script with the web app name as the account name to replace `<identity-name>`
```sql
CREATE USER [<identity-name>] FROM EXTERNAL PROVIDER;
ALTER ROLE db_datareader ADD MEMBER [<identity-name>];
ALTER ROLE db_datawriter ADD MEMBER [<identity-name>];
ALTER ROLE db_ddladmin ADD MEMBER [<identity-name>];
GO
```
For more details, see [Microsoft Docs](https://learn.microsoft.com/en-us/azure/app-service/tutorial-connect-msi-sql-database?tabs=cli%2Cefcore%2Cdotnet#enable-managed-identity-on-app)