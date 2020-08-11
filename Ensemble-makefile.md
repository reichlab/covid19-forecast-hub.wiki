The following instructions can be used to build the weekly COVID-19 Forecast Hub. ensemble This assumes you are working in R (we have tested with R 3.* and 4.*).

1. Clone a version of the `covid19-forecast-hub` repository on your local machine. This should be either a fork or a temporary branch of the actual repository.
1. Clone the [`covidData` repository](https://github.com/reichlab/covidData).
1. In a terminal window, navigate to `covidData/code/data-processing/` and run the `make all` command.
1. Clone the [`covidEnsembles` repository](https://github.com/reichlab/covidEnsembles).
1. In a terminal window, navigate to `covidEnsembles/code/application/weekly-ensemble/` and run the `make all` command.