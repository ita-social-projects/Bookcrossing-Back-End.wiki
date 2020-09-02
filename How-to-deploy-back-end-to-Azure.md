Here lies step-by-step guidance on how to deploy this back-end to Microsoft Azure.

1. Step one - create account on Azure

* Basically you go to this [link](https://signup.azure.com/) and follow the next steps

2. Step two - create Azure App Service

So after you logged into the Azure you need to have a place where you will deploy your application. This place called Azure App Service and basically it's a virtual machine which is fully managed by Azure itself. Only thing you need to do is to create and define what framework will it use and some extra variables. Let's start:

* Go to App Services (Can be located on the top bar and if not search for it)
* Press _Add_ button
* Next fill the Basics page as listed below: 

> Subscription -> Any available

> Resource Group -> BookCrossing-Lv514-Dev or Any available

> Name -> Any available

> Publish -> Code

> Runtime stack -> .NET Core 3.1 (LTS)

> Operating System -> Linux

> Region -> UK South or Any available

> Linux Plan -> Any available 

> Sku and size -> Basic B1

* Press Review + Create
* Press Create

3. Step three - Configure deployment

* Go to your new App Service
* Press the _Deployment Center_ button under Deployment
* Next chose _Local Git_ under Continuous Deployment (CI / CD)
* After chose _App Service build service_
* Press _Finish_

4. Step four - Change Configuration 

* Go to your new App Service
* Press the _Configuration_ button under Settings
* Press _New application settings_ under Application settings
* Next Add such settings:

> ASPNETCORE_ENVIRONMENT = Production

> PROJECT = src/BookCrossingBackEnd/BookCrossingBackEnd.csproj

*  Press _Save_ button 

5. Step five - Change CORS policy (If you have front-end deployed)

* Go to your new App Service

* Press the _CORS_ button under API

* Check the _Enable Access-Control-Allow-Credentials_ field under Request Credentials

* And Paste the link to the front-end site into the empty field under Allowed Origins

6. Step six - Deploy your application manually (Here is how to connect Travis-CI (insert link here) )

If you haven't already installed git you need it now to do finish this part.

* Clone ba