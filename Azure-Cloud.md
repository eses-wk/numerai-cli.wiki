Azure Cloud is the cloud service provided by Microsoft. In this section, we've documented how to sign up for Azure and create a valid Azure Identity for the numerai-cli.

**Important Reminder**: Azure Container Registry fee is starting at $3 USD/month, will add other private docker image registries (Docker Hub/Canister/others) support in future versions.

# Azure Sign Up
You need to sign up for an Azure account and create your Azure Subscription for billing purposes.
1. Create / Sign in to your [Microsoft Account](https://azure.microsoft.com/en-us/)
2. Make sure you can access the [Azure Portal](https://portal.azure.com/)
3. Create an [Azure Subscription](https://learn.microsoft.com/en-us/azure/cost-management-billing/manage/create-subscription#create-a-subscription) for billing purposes. Creating the Subscription is free, there will be charges only when services were used.

# Azure API Keys
After you have an Azure account w/ Subscription and create an administrative IAM user for numerai-cli.
1. Make sure you are signed in to the [Azure Portal](https://portal.azure.com/)

2. Make sure you have an active [Subscriptions](https://portal.azure.com/#view/Microsoft_Azure_Billing/SubscriptionsBlade), create one if you haven't already
- Save your "Subscription ID" locally

3. Create an Application and save the keys locally
- Go to [Azure Active Directory](https://portal.azure.com/#view/Microsoft_AAD_IAM/ActiveDirectoryMenuBlade/~/Overview)
- Add new "App Registration", name your App "numerai-cli", **remember this App name**
- Select "Accounts in this organizational directory only (Default Directory only - Single tenant)" for "Account type"
- Click "Create" to create the app. You have now created a new app that has its own Azure Identity
- Save the "Application (client) ID", "Directory (tenant) ID" locally
  - If you don't know where to find the newly created App, go to [Azure Active Directory](https://portal.azure.com/#view/Microsoft_AAD_IAM/ActiveDirectoryMenuBlade/~/Overview) and find "App Registrations" to see all available Apps
- In "Certificates & secrets", click "New client secret", name your secrets, save the Client Secret value locally

---------------------------------------------------------------------------------------------------------------------------------------------------
**Checkpoint**: at this stage, you should have the following keys, which are required for ```numerai setup -p azure```
- Subscription ID
- Client ID
- Tenant ID
- Client Secret
---------------------------------------------------------------------------------------------------------------------------------------------------

4. Create a new IAM role
- Go to Access Control(IAM) in your [Subscriptions](https://portal.azure.com/#view/Microsoft_Azure_Billing/SubscriptionsBlade)
- Add a custom role, name your role "numerai-cli-role", **remember this role name**. Select "Start from scratch"
- Select the "JSON" tab, overwrite the following "actions" under "permissions" to add the required permission for numerai-cli
```
{
    "properties": {
        "roleName": "numerai-cli-role",
        "description": "Role for Numerai-cli",
        "assignableScopes": [
            "/subscriptions/<YOUR_SUBSCRIPTION_ID(prefilled by Azure)>"
        ],
        "permissions": [
            {
                "actions": [
			"Microsoft.Resources/*",
                    	"Microsoft.Authorization/*",
                    	"Microsoft.AlertsManagement/*",
                    	"Microsoft.Storage/*",
			"Microsoft.ContainerInstance/*",
			"Microsoft.ContainerRegistry/*",
			"Microsoft.Insights/*",
			"Microsoft.OperationalInsights/*",
			"microsoft.web/*"
                ],
                "notActions": [],
                "dataActions": [],
                "notDataActions": []
            }
        ]
    }
}
```
- Click "Next" at the bottom until you reach "Review + Create" 
- Click "Create" to confirm the role creation

5. Assign the IAM role to the Application
- Go to Access Control(IAM) in your [Subscriptions](https://portal.azure.com/#view/Microsoft_Azure_Billing/SubscriptionsBlade)
- From the "Add" dropdown, select "add role assignment", 
- Select "Privileged administrator roles", search and select role "numerai-cli-role" (created in Step 4), and click "Next"
- Assign access to "User, group, or service principal", click "+Select Members", in the search box, **paste the App name "numerai-cli"** (created in Step 2). 
  - Reminder: you must search in the box, the App name will not be shown by default)
- Click "Review + Assign" to assign the role to the Application


NOTES:
- For experienced cloud users, it may seem unsafe to have :* next to resources, but there are a lot of permissions that Numerai CLI needs to run properly now and in the future. Believe it or not, this policy is already ALOT safer that using the stock Admin policy. You can experiment with the least permissions for your own setup, but it most likely will break with future versions of the CLI.


# Architecture
[Pending updated architecture graph]  
We use 4 primary resources in Azure to run your compute Node. The links will take you to the Azure Portal where you can monitor any of these resources for a given node, just visit the link and select the resource with the same name as the node you want to monitor (further directions are given for each resource below).

[Resource Groups](https://portal.azure.com/#view/HubsExtension/BrowseResourceGroups): Each compute node will be stored in a separate resource group, you may check all of the following components by each node

[Azure Function App/ Function](https://portal.azure.com/#blade/HubsExtension/BrowseResourceBlade/resourceType/Microsoft.Web%2Fsites/kind/functionapp): Hosts the webhook (HTTP endpoint) that Numerai calls to trigger your nodes. Function App contains a few async, durable Azure Functions that trigger the Container Instance run. You may check on each of the Functions in "Functions - Functions" for the detailed activity history.

[Azure Container Instance (ACI)](https://portal.azure.com/#view/HubsExtension/BrowseResource/resourceType/Microsoft.ContainerInstance%2FcontainerGroups): This is where your containers will actually run and where you'll want to look if your containers don't seem to be scheduled/running. You may see the cloud usage on the overview page. For more detailed logs, you may check the "Settings - Containers" for Event or Logs.

[Azure Container Registry (ACR)](https://portal.azure.com/#view/HubsExtension/BrowseResource/resourceType/Microsoft.ContainerRegistry%2Fregistries): Used for storing docker images. This is the location to which numerai docker deploy will push your image. There is not much monitoring here, but you can view your images and when they were uploaded. For Azure, all your nodes' images are stored in a central registry. As the majority of the cloud bills come from the use of ACR, future support for other docker image registries will be added.


# Troubleshooting
Please see https://github.com/numerai/numerai-cli/wiki/Troubleshooting for all common Troubleshooting scenarios.


