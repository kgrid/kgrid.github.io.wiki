The goal of the Demo environment is to allow the KGrid team a place to demo software to your stakeholders 
and they can use for acceptance testing purposes. Monkey is hosted on [UMich ITS server](https://github.com/kgrid/kgrid.github.io/wiki/kgrid-test) uses docker container architecture.

* [Library](https://monkey-library.kgrid.org/)
* [Activator](https://monkey-activator.kgrid.org/)

### Docker Environment 
We use docker compose to create the Monkey instance. Monkey Docker Compose can be found in the [KGrid Instances repo](https://github.com/kgrid/kgrid-instances)

#### Create Monkey
```docker-compose up -d```

#### Update Monkey Shelf
```shelfupdate.sh``` script loads the shelf on library and activator.