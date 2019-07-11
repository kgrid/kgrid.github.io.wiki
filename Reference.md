The goal of the Reference environment is to showcase. Lion is hosted on [UMich ITS server](https://github.com/kgrid/kgrid.github.io/wiki/kgrid-test) uses docker container architecture.

* [Library](https://library.kgrid.org/)
* [Activator](https://activator.kgrid.org/)

### Docker Environment 
We use docker compose to create the Lion instance. Lion Docker Compose can be found in the [KGrid Instances repo](https://github.com/kgrid/kgrid-instances)

#### Create Lion
```docker-compose up -d ```

#### Update Lion Shelf
```shelfupdate.sh``` script loads the shelf on library and activator.