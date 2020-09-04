Here lies step-by-step guidance on how to deploy back-end to Microsoft Azure.

1. Step one - create account on Azure

* Basically you go to this [link](https://signup.azure.com/) and follow the next steps

2. Step two - create Azure App Service

So after you logged into the Azure you need to have a place where you will deploy your application. This place called Azure App Service and basically it creates a virtual machine for your needs which is fully managed by Azure itself. Only thing you need to do is to create and define what framework will it use and some extra variables. Let's start:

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
* Next choose _Local Git_ under Continuous Deployment (CI / CD)
* After choose _App Service build service_
* Press _Finish_

4. Step four - Change Configuration 

* Go to your new App Service
* Press the _Configuration_ button under Settings
* Press _New application settings_ under Application settings
* Next Add such settings:

> ASPNETCORE_ENVIRONMENT = Production

> PROJECT = src/BookCrossingBackEnd/BookCrossingBackEnd.csproj

*  Press _Save_ button 

5. Step five - Drop appsettings.json file into service

* Install [FileZilla](https://filezilla-project.org/download.php?type=client)
* Ask one of the developers to give you the latest appsetting.json file
* Open FileZillla and use credentials:

> Host = Deployment Center -> Deployment Credentials -> FTP/FTPS -> FTPS Endpoint

> Username = Deployment Center -> Deployment Credentials -> Username

> Password = Deployment Center -> Deployment Credentials -> Password

* Press _Quickconnect_ button
* Next drag the appsettings.json file from the left to /site/wwwroot on the right
* Close the FileZilla

6. Step six - Deploy your application manually (Skip if you need [CI/CD pipeline](https://github.com/ita-social-projects/Bookcrossing-Back-End/wiki/How-to-configure-Travis-CI-pipeline-for-back-end) )

First we gonna start by getting credentials and Git Clone URL you need to deploy your application. They can be found in Deployment Center -> Deployment Credentials.

* Clone back-end repository on your local machine using _**git clone https://github.com/ita-social-projects/Bookcrossing-Back-End.git**_ command
* Move to folder with cloned repository and run _**rm -rf .git**_ command
* Run _**git init**_ command
* Run _**git remote add origin { _Git Clone URL_ }**_ command
* Run _**git add --all**_ and _**git commit -m "any message"**_ commands
* Run _**git push origin master**_ command 
* Input username and password you got from Deployment Center

7. Step seven - Change CORS policy (If you have [front-end deployed](https://github.com/ita-social-projects/Bookcrossing-Front-End/wiki/How-to-deploy-front-end-to-Azure))

* Go to your new App Service
* Press the _CORS_ button under API
* Check the _Enable Access-Control-Allow-Credentials_ field under Request Credentials
* And Paste the link to the front-end site into the empty field under Allowed Origins
8. Step eight - Get yourself a treat
 
Good job well done.

If you followed every step that means now you have working front and back end deployed on Azure.
