For managing login options you should find the corresponding file on frontend: 
**app.config.ts**

src > app > configs > app.config.ts

## Authentication mode
**authConfiguration: 'option',**

> Is used for managing authentication mode
>   1. use "LoginPassword" for basic authentication
>   2. use "AzureActiveDirectory" for AAD authentication


## Azure Active Directory params
**activeDirectoryConfig:** {

**clientId:** 'xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx',

**tenantId:** xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx',

**authority:** 'https://login.microsoftonline.com/tenant_id/',

}

>  Keeps params about AAD for authenticate users.


## How to integrate with SoftServe AAD

Integration with SoftServe's auth system won't be available on the development stage. So, at the integration stage, you need to take client_id and 
tenant_id from SoftServe authorized person.

