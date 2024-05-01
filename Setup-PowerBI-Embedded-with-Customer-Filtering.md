# Tutorial: Embed a Power BI report in an application for your customers

In this tutorial, you learn how to embed a Power BI report in our sample .NET 8.0 Blazor application, as part of the *embed-for-your-customers* (also known as an *app-owns-data*) solution. In an embed-for-your-customers solution, your app users don't need to sign in to Power BI or have a Power BI license.

In this tutorial, you learn how to embed:

>* A Power BI report.
>* In an embed-for-your-customers app.
>* By using a *service principal*.
>* By using .NET 8.0 / Blazor Server Side.
>* With the `Microsoft.Identity.Web` library (this library is also supported in .NET Core).

## Prerequisites

* A [Power BI Pro](https://learn.microsoft.com/en-us/power-bi/enterprise/service-admin-purchasing-power-bi-pro) or [Premium Per User (PPU)](https://learn.microsoft.com/en-us/power-bi/enterprise/service-premium-per-user-faq) license

* A Power BI workspace with a report

* Your own [Microsoft Entra tenant](https://learn.microsoft.com/en-us/power-bi/developer/embedded/create-an-azure-active-directory-tenant)

* An [Microsoft Entra app](https://learn.microsoft.com/en-us/power-bi/developer/embedded/register-app)

* The Blazor App solution from this repository

* [.NET Core 8 SDK](https://dotnet.microsoft.com/download/dotnet-core) or later

* An integrated development environment (IDE). We recommend one of the following IDEs:

  * [Visual Studio](https://visualstudio.microsoft.com/).

  * [Visual Studio Code](https://code.visualstudio.com/) with the [C# extension](https://code.visualstudio.com/docs/languages/csharp)

## Resources

In this tutorial, you use:

* Power BI REST [Reports API](https://learn.microsoft.com/en-us/rest/api/power-bi/reports), to embed the URL and retrieve the embed token.

* [Microsoft Identity Web authentication library](https://learn.microsoft.com/en-us/azure/active-directory/develop/microsoft-identity-web).

* [Power BI embedded analytics Client APIs](https://learn.microsoft.com/en-us/javascript/api/overview/powerbi/), to embed the report.

## Method

To embed Power BI content in an embed-for-your-customers solution, follow these steps:

1. [Configure your Microsoft Entra app and service principal](#step-1---configure-your-azure-ad-app-and-service-principal).

2. [Get the embedding parameter values](#step-2---get-the-embedding-parameter-values).

3. [Setup server side authentication](#step-3---setup-server-side-authentication).

4. [Customize the client side filter](#step-4---customize-the-client-side-filter).

5. [Run your application](#step-6---run-your-application).

<a name='step-1---configure-your-azure-ad-app-and-service-principal'></a>

## Step 1 - Configure your Microsoft Entra app and service principal

In this tutorial, you use a service principal to authenticate your web app against Microsoft Entra ID. You also need a Microsoft Entra app, which makes it possible to generate an [Microsoft Entra token](https://learn.microsoft.com/en-us/power-bi/developer/embedded/embed-tokens#azure-ad-token). By using the Microsoft Entra token, your web app can call Power BI REST APIs and embed Power BI items, such as reports, dashboards, and tiles.

Follow the [service principal instructions](https://learn.microsoft.com/en-us/power-bi/developer/embedded/embed-service-principal) to create a Microsoft Entra app and enable the app's service principal to work with your Power BI content.

## Step 2 - Get the embedding parameter values

To embed your report, you need the following values:

* [Domain](#domain-and-tenant-id)
* [Tenant ID](#domain-and-tenant-id)
* [Client ID](#client-id)
* [Client secret](#client-secret)
* [Workspace ID](#workspace-id)
* [Report ID](#report-id)

### Domain and tenant ID

If you don't know your domain or tenant ID, see [Find the Microsoft Entra tenant ID and primary domain name](https://learn.microsoft.com/en-us/partner-center/find-ids-and-domain-names#find-the-microsoft-azure-ad-tenant-id-and-primary-domain-name).

>[!NOTE]
>To [embed content for a user on a different tenant (guest user)](https://learn.microsoft.com/en-us/power-bi/developer/embedded/embedded-troubleshoot#azure-ad-token-for-a-different-tenant-guest-user), you need to adjust the `authorityUri` parameter.

### Client ID

To get the client ID GUID (also know as application ID), follow these steps:

1. Log into [Microsoft Azure](https://ms.portal.azure.com/#allservices).

1. Search for App registrations and select the App registrations link.

1. Select the Microsoft Entra app you're using for embedding your Power BI content.

1. From the Overview section, copy the Application (client) ID GUID.

### Client secret

To get the client secret, follow these steps:

1. Log into [Microsoft Azure](https://ms.portal.azure.com/#allservices).

1. Search for **App registrations** and select the **App registrations** link.

1. Select the Microsoft Entra app you're using for embedding your Power BI content.

1. Under **Manage**, select **Certificates & secrets**.

1. Under **Client secrets**, select **New client secret**.

1. In the **Add a client secret** pop-up window, provide a description for your application secret, select when the application secret expires, and select Add.

1. From the **Client secrets** section, copy the string in the **Value** column of the newly created application secret. The client secret value is your _client ID_.

>[!NOTE]
>Make sure you copy the client secret value when it first appears. After navigating away from this page, the client secret will be hidden and you'll not be able to retrieve its value.

### Workspace ID
To get the workspace ID GUID, follow these steps:

1. Sign in to Power BI service.

1. Open the report you want to embed.

1. Copy the GUID from the URL. The GUID is the number between **/groups/** and **/reports/**.
![image](https://github.com/kizantech/azureb2c-poc/assets/1055990/79e325d1-a4c1-46c6-8783-dfb042218ddc)

>[!NOTE]
>To get the workspace ID programmatically, use the [Get Groups](https://learn.microsoft.com/en-us/rest/api/power-bi/groups/getgroups) API.

### Report ID

To get the report ID GUID, follow these steps:

1. Sign in to Power BI service.

1. Open the report you want to embed.

1. Copy the GUID from the URL. The GUID is the number between the **/reports/** and **/ReportSection**.

![image](https://github.com/kizantech/azureb2c-poc/assets/1055990/2c6d47fa-e30f-4226-b2ce-50cf992a988d)

>[!NOTE]
>To get the report ID programmatically, use the [Get Reports In Group](https://learn.microsoft.com/en-us/rest/api/power-bi/reports/getreportsingroup) API.

## Step 3 - Setup server-side authentication

Setup the server-side authentication in your app by creating or modifying the files in the following table.

|File                 |Use  |
|---------------------|-----|
|appsettings.json     |Configure authentication details |

### Create an authentication details file

In this tutorial, the *appsettings.json* file contains sensitive information, such as *client ID* and *client secret*. For security reasons, we don't recommend that you keep this information in the settings file. When embedding in your application, consider a more secure tool, such as [Azure Key Vault](/azure/key-vault/general/overview), to secure sensitive information.

2. Change the following code in *appsettings.json*:

```javascript
"AzureAd": {
  "AuthenticationMode": "ServicePrincipal", // set to ServicePrincipal for App Reg, or MasterUser for PBI username / password
  "AuthorityUrl": "https://login.microsoftonline.com/organizations/",
  "ClientId": "{{Client ID For PowerBI App Reg}}",
  "ClientSecret": "{{Client Secret for PowerBI App Reg}}",
  "TenantId": "{{PowerBI Tenant Id}}",
  "ScopeBase": [ "https://analysis.windows.net/powerbi/api/.default" ],
  "PbiUsername": "", // Only used for MasterUser auth mode
  "PbiPassword": "" // ditto
},
"PowerBI": {
  "WorkspaceId": "", // set to your PowerBI workspace ID
  "ReportId": "" // Set to the Report ID of your desired Report
},
```

3. Fill in the embedding parameter values obtained from [Step 2 - Get the embedding parameter values](#step-2---get-the-embedding-parameter-values).

    * `TenantId` - [Domain and tenant ID](#domain-and-tenant-id)
    * `ClientId` - [Client ID](#client-id)
    * `ClientSecret` - [Client secret](#client-secret)
    * `WorkspaceId` - [Workspace Id](#workspace-id)
    * `ReportId` - [Report Id](#report-id)

<a name='get-the-azure-ad-access-token-and-call-the-power-bi-service'></a>

### Get the Microsoft Entra access token and call the Power BI service

In order to embed Power BI content like reports and dashboards, your app needs to get an [Microsoft Entra token](https://learn.microsoft.com/en-us/power-bi/developer/embedded/embed-tokens#azure-ad-token). To get the token, you need a [configuration object](https://learn.microsoft.com/en-us/javascript/api/overview/powerbi/embed-report#embed-a-new-report).

## Step 4 - Customize the client-side filter

For client-side implementation, you need to create or modify the files that are listed in the following table:

|File                 |Use  |
|---------------------|-----|
|*PowerBI.razor*        |Contains the sample Blazor code for embedding a report|

### Modify the filter for your embedded report

Inside the PowerBI.razor page, you will find a code block that sets a filter for the Report view. This is an example of how to create a Report filter for an embedded report using the Finbuckle Context to filter data to the user's permissioned views.

```javascript
// Embed the report and display it within the div container.
const report = powerbi.embed(reportContainer, config);

const filter: models.IBasicFilter = {
    $schema: "http://powerbi.com/product/schema#basic",
    filterType: models.FilterType.Basic,
    target: {
        table: "Customer",
        column: "Id"
    },
    operator: "In",
    values: ["@CustomerId"] // Sample to filter based on a field. You would use @@CustomerId to set the value to the current CustomerId for example
};
// Replace report's filters with the same target data field.
try {
    await report.updateFilters(models.FiltersOperations.Replace, [filter]);
    console.log("Report filters were replaced.");
}
catch (errors) {
    console.log(errors);
}
```

Here you can change the Filter object to set the value as desired. The @CustomerId will embed the Customer Id from the user context.


## Step 6 - Run your application

After you've followed all previous steps, you're ready to run your application. Try running your application, and experiment with the way your Power BI report is embedded. You can use the [Power BI embedded analytics Client APIs](https://learn.microsoft.com/en-us/javascript/api/overview/powerbi/) to enhance your app by using client-side APIs.

> [!IMPORTANT]
> If you used free embed trial tokens for development, you must buy a capacity for production. Until a capacity is purchased, the *Free trial version* banner continues to appear at the top of the embedded report.

When your app is ready, you can [move your embedded app to production](https://learn.microsoft.com/en-us/power-bi/developer/embedded/move-to-production).

***
Content licensed from Microsoft under CC 4.0. License and source available [here](https://github.com/MicrosoftDocs/powerbi-docs/)