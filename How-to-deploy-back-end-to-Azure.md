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

3. Step three - create Azure App Service