### Truth Data Source
The [COVID-19 Forecast Hub](http://covid19forecasthub.org/) 
collates 
[daily deaths](https://github.com/CSSEGISandData/COVID-19/blob/master/csse_covid_19_data/csse_covid_19_time_series/time_series_covid19_deaths_US.csv)
and [confirmed cases](https://github.com/CSSEGISandData/COVID-19/blob/master/csse_covid_19_data/csse_covid_19_time_series/time_series_covid19_confirmed_US.csv) 
from the Johns Hopkins University's (JHU) 
[Center for System Science and Engineering (CSSE)](https://systems.jhu.edu/) group's 
[COVID-19 github repository](https://github.com/CSSEGISandData/COVID-19) 
as the gold standard reference data for deaths in the US. 

We also collate case and death data from
[NYTimes](https://github.com/nytimes/covid-19-data) and 
[USAFacts](https://usafacts.org/visualizations/coronavirus-covid-19-spread-map/) 
for comparison to JHU.

Hospitalization data are taken from the [HealthData.gov COVID-19 Reported Patient Impact and Hospital Capacity by State Timeseries](https://healthdata.gov/dataset/covid-19-reported-patient-impact-and-hospital-capacity-state-timeseries). 
More details on how these data are used are available in the [technical README](https://github.com/reichlab/covid19-forecast-hub/blob/master/data-processed/README.md#hospitalizations).
Ideally, the data will be available easily through the [EpiData](https://cmu-delphi.github.io/delphi-epidata/) API. 

### Daily Truth Data
We aggregate and format both [Cumulative Death](https://github.com/reichlab/covid19-forecast-hub/blob/master/data-truth/truth-Cumulative%20Deaths.csv) and [Incident Death](https://github.com/reichlab/covid19-forecast-hub/blob/master/data-truth/truth-Incident%20Deaths.csv) truth data from the JHU CSSE group. Although these `csv`s are not explicitly used in the visualization code, they match the "Actual" line in the visualization. This [method](https://github.com/reichlab/covidHubUtils/blob/master/R/get_truth.R#L232) in `covidHubUtils` package creates these truth data csvs.

There are also corresponding methods in `covidHubUtils`, for truths from [NYTimes](https://github.com/reichlab/covidHubUtils/blob/master/R/get_truth.R#L53) and [USAFacts](https://github.com/reichlab/covidHubUtils/blob/master/R/get_truth.R#L138), that downloads and perform aggregation. The data is stored in [data-truth/nytimes/](https://github.com/reichlab/covid19-forecast-hub/tree/master/data-truth/nytimes) and [data-truth/usafacts/](https://github.com/reichlab/covid19-forecast-hub/tree/master/data-truth/usafacts)

### Weekly Truth Data
Weekly cumulative counts are the reported values as of the Saturday of each week.  For example, the weekly cumulative count for the week ending Saturday, August 1, 2020 is equal to the reported daily cumulative count for Saturday, August 1, 2020.

Weekly incident counts are calculated as the difference between consecutive weekly cumulative counts. For example, the weekly incident count for the week ending Saturday, August 1, 2020 is the difference between the weekly cumulative count for Saturday, August 1, 2020 and the weekly cumulative count for Saturday, July 25, 2020.

### Aggregation to State and National Level
The cumulative and incident counts at the state level are calculated by summing reported cumulative and incident counts in the JHU data file across all locations with the same value for the `Province_State` field. This includes some "county-level" records for which we do not request forecasts. These are records with a five-digit FIPS code beginning with `80` or `90`, corresponding to "Out of State" or "Unassigned" locations.  For this reason, the counts at the state level may in general be larger than the sum of the counts for the counties within a given state.

Special case: DC is recorded in the truth data with both county code 11001 and state code 11. We have made the decision to omit the county level data since it is duplicated by the state level data.

The counts at the national level are calculated as the sum of counts for all locations in the JHU data file. This includes counts for the Diamond Princess cruise ship, and so the counts for the state level again do not sum to the counts for the national level.

### Visualization Truth Data
The `Actual` line in the visualization is based on [the JHU CSSE group](https://github.com/CSSEGISandData/COVID-19/blob/master/csse_covid_19_data/csse_covid_19_time_series/time_series_covid19_deaths_US.csv) truth data. The visualization uses this [Cumulative Death JSON](https://github.com/reichlab/covid19-forecast-hub/blob/master/visualization/vis-master/covid-csv-tools/dist/truth/Cumulative%20Deaths.json), and this [Incident Death JSON](https://github.com/reichlab/covid19-forecast-hub/blob/master/visualization/vis-master/covid-csv-tools/dist/truth/Incident%20Deaths.json). This [python script creates](https://github.com/reichlab/covid19-forecast-hub/blob/master/data-truth/get_visualization_truth_json_from_csv.py) these JSONS.

The [actual data the visualization uses (Forecasts + Truth Data) is in this folder](https://github.com/reichlab/covid19-forecast-hub/tree/master/visualization/vis-master/src/assets/data). These JSONs are created with the commands in [0-init-vis.sh](https://github.com/reichlab/covid19-forecast-hub/blob/master/visualization/0-init-vis.sh) using [the truth data](https://github.com/reichlab/covid19-forecast-hub/tree/master/visualization/vis-master/covid-csv-tools/dist/truth) when the visualization is built. The file called "season-latest" is the default view, which is also Cumulative Deaths. For each State key in the JSON, there is an `Actual` object that contains the truth data in the visualization. [More on the JSON structure here](https://github.com/reichlab/covid19-forecast-hub/tree/master/visualization/vis-master/src/assets/data). 

### Zoltar Truth Data
The Zoltar truth data is created with this [method](https://github.com/reichlab/covidHubUtils/blob/master/R/get_truth.R#L417) in `covidHubUtils` and is stored[here](https://github.com/reichlab/covid19-forecast-hub/blob/master/data-truth/zoltar-truth.csv).

### Truth Data Update Schedule
JHU, NYTimes and USAFacts truth data are [updated every Sunday at 12PM through Github Action CI](https://github.com/reichlab/covid19-forecast-hub/actions?query=workflow%3A%22Update+JHU%2C+NY+Times%2C+USAFacts+truth+data+weekly%22). 

### GitHub Action
This active [workflow](https://github.com/reichlab/covid19-forecast-hub/actions/workflows/active_update_truth_weekly.yml) is responsible for running the truth update weekly, and can be manually activated as well if triggered. The configuration for this workflow is defined [here](https://github.com/reichlab/covid19-forecast-hub/blob/master/.github/workflows/active_update_truth_weekly.yml)

This deprecated [workflow](https://github.com/reichlab/covid19-forecast-hub/actions/workflows/deprecated_update_truth_weekly.yml) is the previous version used, which did not unit test the truth data before aggregation, but it can still be triggered manually if needed. The configuration for this workflow is defined [here](https://github.com/reichlab/covid19-forecast-hub/blob/master/.github/workflows/deprecated_update_truth_weekly.yml)

### Truth Unit-Test
The JHU truth data is unit-tested through 2 phases 

* [Tests](https://github.com/reichlab/covidData/tree/master/tests/testthat) in covidData to ensure that package is faithful to the raw source data at the county level, and that aggregation is done correctly.
* [Tests](https://github.com/reichlab/covidHubUtils/blob/master/tests/testthat/test-get_truth.R) in covidHubUtils to make sure the functions are faithful to the covidData outputs, and that we have all the correct locations, timezeros, etc as required for the specific file