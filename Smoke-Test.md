
## Overview
A Circle Ci job is in place that runs a series for simple [Postman](https://www.getpostman.com/) [tests](https://github.com/kgrid/kgrid-smoketest/blob/master/tests/monitor.postman_collection.json) against the [KGrid Instances](https://github.com/kgrid/kgrid.github.io/wiki/kgrid-instances).  The Circle Ci job posts a message on the KGrid Core channel if any environment is doesn't not pass the smoke tests. The test check the activator and library heath endpoints. 

The Job runs twice a day 8am and 4pm.

## Resources
- [CircleCi Job](https://circleci.com/gh/kgrid/kgrid-smoketest)
- [GitHub Smoke Test](https://github.com/kgrid/kgrid-smoketest)