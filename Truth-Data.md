### Truth Data Source
The visualization aggregates [daily reports containing death data from the JHU CSSE group](https://github.com/CSSEGISandData/COVID-19/blob/master/csse_covid_19_data/csse_covid_19_time_series/time_series_covid19_deaths_US.csv) as the gold standard reference data for deaths in the US. 

### Daily Truth Data Reporting
We aggregate and format both [Cumulative Death](https://github.com/reichlab/covid19-forecast-hub/blob/master/data-truth/truth-Cumulative%20Deaths.csv) and [Incident Death](https://github.com/reichlab/covid19-forecast-hub/blob/master/data-truth/truth-Incident%20Deaths.csv) truth data from the JHU CSSE group. Although these `csv`s are not explicitly used in the visualization code, they match the "Actual" line in the visualization. This [python script creates](https://github.com/reichlab/covid19-forecast-hub/blob/master/data-truth/get-truth-data.py) these truth data csvs.

### Visualization Truth Data
The `Actual` line in the visualization is based on [the JHU CSSE group](https://github.com/CSSEGISandData/COVID-19/blob/master/csse_covid_19_data/csse_covid_19_time_series/time_series_covid19_deaths_US.csv) truth data. The visualization uses this [Cumulative Death JSON](https://github.com/reichlab/covid19-forecast-hub/blob/master/visualization/vis-master/covid-csv-tools/dist/truth/Cumulative%20Deaths.json), and this [Incident Death JSON](https://github.com/reichlab/covid19-forecast-hub/blob/master/visualization/vis-master/covid-csv-tools/dist/truth/Incident%20Deaths.json). This [python script creates](https://github.com/reichlab/covid19-forecast-hub/blob/master/data-truth/zoltar-truth-data.py) these JSONS.

The [actual data the visualization uses (Forecasts + Truth Data)](https://github.com/reichlab/covid19-forecast-hub/tree/master/visualization/vis-master/src/assets/data) is in this folder. These JSONs is created through the commands in [0-init-vis.sh](https://github.com/reichlab/covid19-forecast-hub/blob/master/visualization/0-init-vis.sh) using [the truth data](https://github.com/reichlab/covid19-forecast-hub/tree/master/visualization/vis-master/covid-csv-tools/dist/truth) when the visualization is built. The file called "season-latest" is the default view, which is also  Cumulative Deaths. For each State key in the JSON, there is an `Actual` object that contains the truth data in the visualization. [More on the JSON structure here](https://github.com/reichlab/covid19-forecast-hub/tree/master/visualization/vis-master/src/assets/data). 

### Zoltar Truth Data
The Zoltar truth data is created with [this python script](https://github.com/reichlab/covid19-forecast-hub/blob/master/data-truth/zoltar-truth-data.py) and can be found [here](https://github.com/reichlab/covid19-forecast-hub/blob/master/data-truth/zoltar-truth.csv).

### Truth Data Update Schedule
All truth data are [updated daily with Travis CI](https://github.com/reichlab/covid19-forecast-hub/blob/master/travis/update-truth.sh) around 6:30AM EST.