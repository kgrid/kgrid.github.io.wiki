The release of code can be performed via [Circle CI](https://circleci.com/gh/kgrid).  Using [Circle CI](https://circleci.com/gh/kgrid)'s API we trigger a job and pass information to the job about the release.  The [Circle CI](https://circleci.com/gh/kgrid) job configuration handles the release based on the parameters passed.

We have three types of Releases, 
- **Shared Java Components** - [Shelf](#shelf), [Adapters](#adapters) are released to maven central and used by [Activator](#activator) and [Library](#library) applications.  
- **KGrid Applications** [Activator](#activator) and [Library](#library) are applications the are deployed to servers and released as GitHub Releases.
- **Knowledge Objects** -  we release KO collections in the same way we release other components. We create tags and releases in GitHub.  [Example Collection](https://github.com/kgrid-objects/example-collection/releases), [IPP Collection/](https://github.com/kgrid-objects/ipp-collection/releases), [CPIC Collection](https://github.com/kgrid-objects/cpic-collection/releases), etc

This CLI will help you trigger a Release of the KGrid components.  

## Release CLI 

This [Release CLI](https://github.com/kgrid/kgrid-release-cli) will help you trigger a Release of the KGrid components. The CLI handles Shared Components, KGrid Applications, Knowledge Objects.  The CLI triggers release process defined in the component.

## Circle CI

Here is an example of a release script executed on circleic. Normal builds are trigger by pushes of code and the Release triggered by the API passing in in the build_parameters call.

## Release Requirements

 * **Tagging** - Given a version number MAJOR.MINOR.PATCH, increment the:

    * MAJOR version when you make incompatible API changes,
    * MINOR version when you add functionality in a backwards-compatible manner, and
    * PATCH version when you make backwards-compatible bug fixes.

    See [Semantic Versioning](https://semver.org/)

 *  **Release Title**  Activator 1.0.9 for example

 *  **Release Description**  short description of the changes in this release following this format
      > #### Component Name #.#.# 
      >
      >  Improvements
      >
      >  Bug Fixes
      >
      >  Upgrade Steps
      >
      >  Breaking Changes
      >
      >  Other Changes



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

**No CircleCi build** 

The prepare resets in two commits.  No need for CircleCi to build these commits, we can tell CircleCi to skipp this 
builds but having the commit comment contain _[skip ci]

```-DscmCommentPrefix="Release [skip ci] "```



