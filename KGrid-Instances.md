KGrid has several instances in our delivery pipeline, each stage in the sequence tests the code from 
a different perspective. Each successive stage becomes more production-like in its testing and provides 
more confidence in the code as it progresses through the pipeline.  Details on the instances can be found in the [instances repository](https://github.com/kgrid/kgrid-instances)

![](img/kgrid_instances.png)

#### Integration (Chipmunk)
The goal of the Integration environment is to combine and validate the work of the entire project team so 
it can be tested before being promoted to the Testing Environment. The Integration environment is hosted on Heroku. CircleCI deploys to the heroku environment with each commit.

* [Library](https://kgrid-library.herokuapp.com/)
* [Activator](https://kgrid-activator.herokuapp.com)


#### Test (Hippo)
The goal of the Test test environment is to allow human testers to exercise new and changed code via either 
automated checks or non-automated techniques. The KGrid team will use this environment for acceptance testing purposes. Hippo Test environment is hosted on [UMich ITS server](https://github.com/kgrid/kgrid.github.io/wiki/kgrid-test) uses docker container architecture.

* [Library](https://hippo-library.kgrid.org/)
* [Activator](https://hippo-activator.kgrid.org/)

Further details of the Test (Hippo) instance can be found at [Test (Hippo)](https://github.com/kgrid/kgrid.github.io/wiki/test)

#### Demo (Monkey)
The goal of the Demo environment is to allow the KGrid team a place to demo software to your stakeholders 
and they can use for acceptance testing purposes. Monkey is hosted on [UMich ITS server](https://github.com/kgrid/kgrid.github.io/wiki/kgrid-test) uses docker container architecture. 

* [Library](https://monkey-library.kgrid.org/)
* [Activator](https://monkey-activator.kgrid.org/)

Further details of the Demo (Monkey) instance can be found at [Sandbox (Monkey)](https://github.com/kgrid/kgrid.github.io/wiki/sandbox)

#### Reference (Lion)
The goal of the Reference environment is to showcase KGrid application framework and Knowledge Objects. Lion is hosted on [UMich ITS server](https://github.com/kgrid/kgrid.github.io/wiki/kgrid-test) uses docker container architecture.

* [Library](https://library.kgrid.org/)
* [Activator](https://activator.kgrid.org/)

Further details of the Reference (Lion) instance can be found at [Reference)](https://github.com/kgrid/kgrid.github.io/wiki/Reference)