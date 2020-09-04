Here you can find step-by-step guidance on how to configure CI/CD pipeline using Travis-CI.

1. Step one - create account on Travis-CI

You need an account so you can create a pipeline, duh.

* Basically you go to this [link](https://travis-ci.org/signup) and follow the next steps

2. Step two - add new repository

* Press the _+_ button
* Press Sync Account
* Toggle the slide next to the back-end repository
* Don't leave this page!

3. Step three - change settings

* Press _Settings_ button next to the name of repository

* Add Environment Variables as listed below: 

> AZURE_WA_PASSWORD = {Password from  [Azure App Service](https://github.com/ita-social-projects/Bookcrossing-Back-End/wiki/How-to-deploy-back-end-to-Azure) }

> AZURE_WA_SITE = {Git Clone URL from [Azure App Service](https://github.com/ita-social-projects/Bookcrossing-Back-End/wiki/How-to-deploy-back-end-to-Azure) but only part between https:// **and** .scm }

> AZURE_WA_USERNAME = {Username from [Azure App Service](https://github.com/ita-social-projects/Bookcrossing-Back-End/wiki/How-to-deploy-back-end-to-Azure) but put \ before $ sign}

> SONAR_TOKEN = {Token from [SonarCloud](https://github.com/ita-social-projects/Bookcrossing-Back-End/wiki/How-to-configure-SonarCloud-analysis-for-back-end)}

* Go to [.travis.yml](https://github.com/ita-social-projects/Bookcrossing-Back-End/blob/develop/.travis.yml) file and change in the first line of the script /k:"{ _Key_ from [SonarCloud](https://github.com/ita-social-projects/Bookcrossing-Back-End/wiki/How-to-configure-SonarCloud-analysis-for-back-end) }"

* Go to [.travis.yml](https://github.com/ita-social-projects/Bookcrossing-Back-End/blob/develop/.travis.yml) file and change in the first line of the script /o:" { _Organization name_ from [SonarCloud](https://github.com/ita-social-projects/Bookcrossing-Back-End/wiki/How-to-configure-SonarCloud-analysis-for-back-end) }"

* Go to [.travis.yml](https://github.com/ita-social-projects/Bookcrossing-Back-End/blob/develop/.travis.yml) file and change addons -> sonarcloud -> organization: "{ _Organization name_ from [SonarCloud](https://github.com/ita-social-projects/Bookcrossing-Back-End/wiki/How-to-configure-SonarCloud-analysis-for-back-end) }"

4. Step four - enjoy the view

Good job!