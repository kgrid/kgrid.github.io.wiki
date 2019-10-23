# Deployment 

We deploy the KGrid Library and Activator applications as docker images.  They run on [KGrid-ITS-Server](https://github.com/kgrid/kgrid-config/wiki/KGrid-ITS-Server).  Each of the instance us defined in [KGrid- Instances](https://github.com/kgrid/kgrid-instances).  The deploy process is 

1. create docker image via release process
1. update docker compose file the defines an instance( hippo, monkey or lion)
1. run docker compose up to start new instance with the new images on the [KGrid-ITS-Server](https://github.com/kgrid/kgrid-config/wiki/KGrid-ITS-Server)

Further details on the deploy process are defined in the README in the [KGrid- Instances](https://github.com/kgrid/kgrid-instances) repository.

##### Note [Chipmunk](https://github.com/kgrid/kgrid.github.io/wiki/integration) is a heroku instance for KGrid Library and Activator.  It is deployed via the CircleCi jobs for each push to the github repositories. 