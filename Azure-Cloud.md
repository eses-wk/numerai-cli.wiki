Azure Cloud is the cloud service provided by Microsoft. In this section, we've documented how to Sign Up for Azure and create an IAM user for the numerai-cli.

**Important Reminder**: Azure Container Registry fee is starting at $3 USD/month, will add other private docker image registries (Docker Hub/Canister support in future versions.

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

3. Create an Azure Identity and save the Credentials locally
- Go to [Azure Active Directory](https://portal.azure.com/#view/Microsoft_AAD_IAM/ActiveDirectoryMenuBlade/~/Overview)
- Add new "App Registration", name your app "numerai-cli", **remember this app name**
- Select "Accounts in this organizational directory only (Default Directory only - Single tenant)" for "Account type"
- Click "Create" to register the app
- Select the App Registration that you just created
- In "Certificates & secrets", click "New client secret", name your secrets, save the client secret value locally, **you will not see the value again**
- Save the "Application (client) ID", "Directory (tenant) ID" locally

---------------------------------------------------------------------------------------------------------------------------------------------------
Checkpoint: at this stage, you should have the following keys, which are required to ```numerai setup -p azure```
- Subscription ID
- Client ID
- Tenant ID
- Client Secret
---------------------------------------------------------------------------------------------------------------------------------------------------


4. Create a new IAM role
- Go to Access Control(IAM) in your [Subscriptions](https://portal.azure.com/#view/Microsoft_Azure_Billing/SubscriptionsBlade)
- Add a custom role, name your role "numerai-cli-role", **remember this role name**. Select "Start from scratch"
- in the JSON tab, paste the "actions" under "permissions" to add the required permission for numerai-cl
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

5. Assign the IAM role to the Application's Identity
- Go to Access Control(IAM) in your [Subscriptions](https://portal.azure.com/#view/Microsoft_Azure_Billing/SubscriptionsBlade)
- From the "Add" dropdown, select "add role assignment", 
- Select "Privileged administrator roles", search and select the role name created in Step 4 - "numerai-cli-role", and click "Next"
- Assign access to "User, group, or service principal", click "+Select Members", in the search box, **paste the app name from Step 2 "numerai-cli"** (you must search in the box, the app name will not shown by default)
- Click "Review + Assign" to assign the role to the Application






