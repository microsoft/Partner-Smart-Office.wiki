* [How do I address the your account does not have access to this data error?](https://github.com/Microsoft/Partner-Smart-Office/wiki/FAQ#how-do-i-address-the-your-account-does-not-have-access-to-this-data-error)
* How do I fix AADSTS50011: The reply UR specified in the request does not match the reply URLs configured for the application?

### How do I address the your account does not have access to this data error? 

There are two reasons this error could occur. The first reason is that the customer has revoked your access to their tenant. The second possibility is that the Microsoft Graph service principal is missing from the customer's Azure AD tenant.

### How do I fix AADSTS50011: The reply URL specified in the request does not match the reply URLs configured for the application?

The Azure AD application being used for portal authentication does not have a valid reply URL specified. One of the reply URL values should be **http://<thewebapp>.azurewebsites.net/signin-oidc**, perform the following to add this configuration

1. Login to https://portal.azure.com and click on the Azure Active Directory icon found on the left
2. Click on App registration and choose **All apps** from the dropdown
3. Click the application created for the web portal and then click settings
4. Click **Reply URLs**, then add **http://<thewebapp>.azurewebsites.net/signin-oidc**, and click save. Be sure to add the appropriate URL.