Here you can find step-by-step guidance on how to create analysis of your project using SonarCloud and connecting it to Travis-CI

1. Step one - create account on Travis-CI

* Basically you go to this [link](https://sonarcloud.io) and follow the next steps

2. Step two - Create organisation (Optional)

Ask the product owner to add you to the organisation or create one yourself

* Press _Choose an organization on GitHub_ button
* Choose the organisation
* Select back-end repository and press _Save_ button
* Continue following next steps creating new organisation

3. Step three - Add project

* Press _Analyze new project_ button
* Choose the repository name
* Press _Set Up_ button
* Choose the _With Travis CI_ option
* This token is needed as value of SONAR_TOKEN variable in [Travis-CI](https://github.com/ita-social-projects/Bookcrossing-Back-End/wiki/How-to-configure-Travis-CI-pipeline-for-back-end)
* In step 3 value of sonar.projectKey is used as _Key_ in the [.travis.yml](https://github.com/ita-social-projects/Bookcrossing-Back-End/blob/develop/.travis.yml)
* In step 3 value of sonar.organization is used as _Organization name_ in the [.travis.yml](https://github.com/ita-social-projects/Bookcrossing-Back-End/blob/develop/.travis.yml)

4. Step four - Get yourself a cookie

Well done!