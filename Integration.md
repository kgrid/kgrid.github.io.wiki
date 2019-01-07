The goal of the Integration environment is to combine and validate the work of the entire project team so it can be tested before being promoted to the Testing Environment. The Integration environment is hosted on [Heroku](https://dashboard.heroku.com). [CircleCI](Circle-CI) deploys to the heroku environment with each commit.

* [KGrid Activator](https://kgrid-activator.herokuapp.com/)
* [KGrid Library](https://kgrid-library.herokuapp.com/)

### Deployment
We use [heroku-maven-plugin](https://github.com/heroku/heroku-maven-plugin). The circle ci job for activator and library uses the maven heroku:deploy goal to deploy the application to heroku.

*NOTE* Each deployment to heroku erases the existing shelf. Each deployment rebuilds the shelf using github released objects.

### Useful Links
* https://www.callicoder.com/deploy-host-spring-boot-apps-on-heroku/
* https://dzone.com/articles/spring-boot-heroku-and-cicd
* https://devcenter.heroku.com/articles/deploying-java-applications-with-the-heroku-maven-plugin