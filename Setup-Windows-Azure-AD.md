# Register the REST API Service Windows Azure Active Directory 

### Step 1: Get A Windows Azure Active Directory tenant

Before running this sample, you will need to create an Azure Active Directory tenant and register the client and service in the sample with Azure AD and update the sample with your tenant information.

If you don’t have your own Windows Azure AD tenant, please follow the [Create a New Directory Tenant and Add a User](http://msdn.microsoft.com/en-us/library/windowsazure/79e09d59-08b9-446a-8ead-209134a4326d#BKMK_Working) section in Windows Store app walk
through to create one.

**IMPORTANT:** Come back here after creating your tenant. Do not go through the rest of the Windows Store walkthrough. :-)
 
Once you've created your Windows Azure AD tenant, note the URL you receive (in https://login.windows.net/*domainName*.onmicrosoft.com format) for use with the REST API Service.
 

### Step 2: Register the client and service applications in AAD and update the sample


* In the Azure AD portal, select your tenant.
* Click Add at the bottom of the page
* Enter “TodoListService” as the name
* Choose the "Web application or Web API" option.
* Enter http://localhost:8888/login as the Sign-In URL
* Enter “http://localhost:8888/auth/provider/callback” as the App ID URI and click next.
* Choose Single Sign on as this sample doesn’t need to read or write graph data.

**IMPORTANT:** When the page is displayed with your Application configured, make sure you make not of the ***Client ID*** field as you will need this for configuration.

### What did I just do?

You just told your tenant that you are hosting a webservice on a particular URI and have requested that Windows Azure AD allow users of Windows Azure Active Directory who have their own organizational accounts to access this REST API service through their client applications they may use. Client applications will also need to be configured to communicate to the REST API service and be registered with Windows Azure AD. You can learn how to do that through one of the ADAL library walkthroughs.

You can now build your REST API service using the [next step of the walkthrough](../wiki/Setup-Node-Server) or you can simply configure the existing server

