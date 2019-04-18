The goal of the Test(Hippo) environment is to allow human testers to exercise new and changed code via either automated checks or non-automated techniques. The KGrid team will use this environment for acceptance testing purposes. Hippo Test environment is hosted on ITS server uses docker container architecture. 

* [Activator](https://hippo-activator.kgrid.org/)
* [Library](https://hippo-library.kgrid.org/)

### Docker Environment 
We use docker compose to create the Hippo instance. Hippo Docker Compose can be found in the [KGrid Instances repo](https://github.com/kgrid/kgrid-instances/hippo)

#### Create Hippo
Update the Hippo environment but navigation the hippo docker-compose file and executing
```docker-compose up -d ```

#### Update Hippo Shelf
```hippoupdate.sh``` script loads the shelf on library and activator.

