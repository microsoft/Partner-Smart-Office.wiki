Partner Smart Office is an open source solution that demonstrates how to aggregate physical and virtual information for a customer. Please note that this project is actively being developed. So, there will be significant modifications to core structure for a period of time. These changes could prevent you from being able to directly update to the latest version without redeploying the solution. 

## Deploying
It is recommended that you leverage the [deployment script](https://raw.githubusercontent.com/Microsoft/Partner-Smart-Office/master/scripts/Deploy-PartnerSmartOffice.ps1) to deploy this solution. This script will create and configure the required Azure AD application, and then it will deploy the solution using this [ARM template](https://raw.githubusercontent.com/Microsoft/Partner-Smart-Office/master/azuredeploy.json). If you have an existing Azure AD application and you know the appropriate values for the template parameters, then you can deploy the ARM template directly by clicking the _Deploy to Azure_ button found below 

[![Deploy to Azure](https://azuredeploy.net/deploybutton.png)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FMicrosoft%2FPartner-Smart-Office%2Fmaster%2Fazuredeploy.json)
      
Once this solution has been successfully deployed you will have a resource group that contains the following Azure resources      

- An instance of **Application Insights** that is used to capture exceptions and telemetry for the function and web applications. 
- An instance of **Azure Functions** used to pull and process information from the Microsoft Graph and Partner Center APIs.
- An instance of **Azure Cosmos DB** used to store all information processed upon successful execution of the function application. 
- An instance of **Key Vault** used to store all sensitive information such as the application secrets. 
- A **storage account** configured using LRS
- A **web application** that is used to manage the creation and modification of environments

## Getting Started 
This solution will not have any environments configured after it is deployed. To create an environment you will need to browse to the web application that was created during the deployment. Perform the following to create an environment 