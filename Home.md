Partner Smart Office is an open source solution that demonstrates how to aggregate physical and virtual information for a customer. Please note that this project is actively being developed. So, there will be significant modifications to core structure for a period of time. These changes could prevent you from being able to directly update to the latest version without redeploying the solution. 

## Deploying
It is recommended that you leverage the [deployment script](https://raw.githubusercontent.com/Microsoft/Partner-Smart-Office/master/scripts/Deploy-PartnerSmartOffice.ps1) to deploy this solution. This script will create and configure the required Azure AD application, and then it will deploy the solution using this [ARM template](https://raw.githubusercontent.com/Microsoft/Partner-Smart-Office/master/azuredeploy.json). If you have an existing Azure AD application and you know the appropriate values for the template parameters, then you can deploy the ARM template directly by clicking the _Deploy to Azure_ button found below 

[![Deploy to Azure](https://azuredeploy.net/deploybutton.png)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FMicrosoft%2FPartner-Smart-Office%2Fmaster%2Fazuredeploy.json)
      
Once this solution has been successfully deployed you will have a resource group that contains the following Azure resources      

- An instance of **Application Insights** that is used to capture exceptions and telemetry for the function and web applications. 
- An instance of **Azure Functions** used to pull and process information from the Microsoft Graph and Partner Center APIs.
- An instance of **Azure Cosmos DB** used to store all information processed upon successful execution of the function application. 
- An instance of **Key Vault** used to store all sensitive information such as the application secrets. 
- A **storage account** used to enqueue object to trigger the execution of various operations within the Azure Function application.
- A **web application** that is used to manage the creation and modification of environments

## Getting Started 
This solution will not have any environments configured after it is deployed. To create an environment you will need to browse to the web application that was created during the deployment. Perform the following to create an environment 

1. Click the *Add New Envrionment* link 
2. Use the following tables as a guide to complete the form

    | Field Name | Description | 
    | ---------- | ----------- |
    | Friendly Name | This is a name you can use to quickly identify the environment. |
    | Id | The value for this field will depend on the type of environment being configured. If it is a CSP environment then it should the *AccountId* value for the reseller found in Partner Center. If it is an EA environment then it is should be the Azure AD tenant identifier associated with the EA. | 
    | Environment Type | This should be set to **CSP** or **EA**. No other value is premitted. |
    
    ### Azure AD Application Configurations

    | Field Name | Description | 
    | ---------- | ----------- |
    | Application Identifier | This is the Application ID value of the Azure AD application that you wish to use to access the required resources. Please note that this can be the same application used when deploying the solution. |
    | Application Secret | This is the application secret associated with the application. Please note that this can be the same application secret you specified during deployment. |
    | Service Address | This value should be configured to **https://graph.microsoft.com** |
    | Tenant Identifier | This value should be configured to the Azure AD tenant identifier for the tenant where the application was created. |

    ### Partner Center Configurations

    | Field Name | Description | 
    | ---------- | ----------- |
    | Application Identifier | This should be the identifier of the application configured for Partner Center. You can obtain this information from the App Management section in Partner Center. |
    | Application Secret | This should be a secret value associated with the Azure AD application. You can obtain this value from the App Management section in Partner Center. |
    | Service Address | This value should be configured to **https://api.partnercenter.microsoft.com** unless the reseller you are connected is one of the sovereign clouds. |
    | Tenant Identifier | This should be the **Account ID** value found in the App Management section of Partner Center. |

3. Click the *Add* button to save the new environment    