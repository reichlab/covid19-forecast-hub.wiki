## Forecast Hub CI setup

The forecast hub uses Github Actions and Travis CI for running builds on PRs as well as commits to the `master` branch.

- Github Actions: This is used for validating PRs. You can see the PR validation runs [here](https://github.com/reichlab/covid19-forecast-hub/actions?query=workflow%3A%22Node.js+CI%22).  

- Travis CI: Travis is used to run the manual (as well as cron) job to upload new forecasts to Zoltar. You can access the Travis CI build [here](https://travis-ci.com/github/reichlab/covid19-forecast-hub/builds). 
  - The Travis job is a cron job that runs daily. It can also be manually triggered by adding the "`FORCE_ZOLTAR`" keyword in your commit message to `master`. 