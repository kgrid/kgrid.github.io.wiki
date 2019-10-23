The release of code can be performed via [Circle CI](https://circleci.com/gh/kgrid).  Using [Circle CI](https://circleci.com/gh/kgrid)'s API we trigger a job and pass information to the job about the release.  The [Circle CI](https://circleci.com/gh/kgrid) job configuration handles the release based on the parameters passed.

We have three types of Releases, 
- **Shared Java Components** - [Shelf](#shelf), [Adapters](#adapters) are released to maven central and used by [Activator](#activator) and [Library](#library) applications.  
- **KGrid Applications** [Activator](#activator) and [Library](#library) are applications the are deployed to servers and released as GitHub Releases.
- **Knowledge Objects** -  we release KO collections in the same way we release other components. We create tags and releases in GitHub.  [Example Collection](https://github.com/kgrid-objects/example-collection/releases), [IPP Collection/](https://github.com/kgrid-objects/ipp-collection/releases), [CPIC Collection](https://github.com/kgrid-objects/cpic-collection/releases), etc

This CLI will help you trigger a Release of the KGrid components.  

## Release CLI 

This [Release CLI](https://github.com/kgrid/kgrid-release-cli) will help you trigger a Release of the KGrid components. The CLI handles Shared Components, KGrid Applications, Knowledge Objects.  

[Release CLI](https://github.com/kgrid/kgrid-release-cli) uses the CircleCI API to trigger a job with some added build parameters
1. Triggers CircleCI job (each component has a special release step in their CircleCI script)
     1. build test
     1. create github release
1. if Shared Component deploy to maven
1. if KGrid Application create docker image

## Circle CI

Here is an example of a release script executed on [circle ci](https://github.com/kgrid/kgrid.github.io/wiki/Circle-CI). Normal builds are trigger by pushes of code and the Release triggered by the API passing in in the build_parameters call.


##### NOTE Object Releases
Currently we release our objects as a zip of all of the KOs. Each ko project should have a _package_ 
script zips up the ko objects into a zip file.  Heroku and ITS Demo/Test servers have scripts that
pull all of the ko zip files from the projects and uses them to create a shelf. See ITS 
[create shelf](https://github.com/kgrid/kgrid-config/blob/master/kgrid-test/create_shelf.sh) or 
the script used for the heroku 
[create shelf](https://github.com/kgrid/kgrid-activator/blob/master/.circleci/create_shelf.sh) exeucted during the circleci builds. 

## Good To Know

**Timing**

After you successfully release (CircleCi Job completes), the component will be published to [Central repo](https://repo.maven.apache.org/maven2/org/kgrid/), typically within 10 minutes, though updates to search.maven.org can take up to two hours.

**Settings file**

In this repo a [settings.xml](https://github.com/kgrid/kgrid-config/blob/master/release/settings.xml) file exists that could be used to run a maven release locally. You can use this setting.xml simple to get the snapshot repository included in your dependency scan. 

**Test out Release withDry Run**

To make sure everything is ready to be released (no snapshots etc), you can run the release locally using the dry run switch.  You can have any local changes, run the following, -B is for a batch mode not interaction.

``` mvn release:clean release:prepare -B -DdryRun=true ``` 

Run _mvn release:clean_ after to tidy up the mess prepare makes





