# Deployment 


We have three types of deployments, 
- **Shared Java Components** - [Shelf](#shelf), [Adapters](#adapters) are released to [maven central](https://github.com/kgrid/kgrid.github.io/wiki/OSS-Repos) during the release process.  
- **KGrid Applications** [Activator](#activator) and [Library](#library) are released to GitHub and a Docker image of that release is created and published to Docker Hub.  More information [Docker KGrid(https://github.com/kgrid/kgrid.github.io/wiki/docker).  Once the images are in place we update the docker compose files for the particular instance. See [KGrid Instances](https://github.com/kgrid/kgrid-instances).

- **Knowledge Objects** -  we release KO collections in the same way we release other components. We create tags and releases in GitHub.  [Example Collection](https://github.com/kgrid-objects/example-collection/releases), [IPP Collection/](https://github.com/kgrid-objects/ipp-collection/releases), [CPIC Collection](https://github.com/kgrid-objects/cpic-collection/releases), etc
