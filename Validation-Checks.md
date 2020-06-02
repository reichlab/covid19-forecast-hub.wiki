## Running Validations Locally

### For Mac

1. Install Python3.x https://www.python.org/downloads/
1. Clone the repository git clone https://github.com/reichlab/covid19-forecast-hub.git
1. Add your files to `data-processed/<TeamName>-<ModelName>`
1. Run these commands for one-time setup
```
sudo easy_install pip
pip3 install --upgrade setuptools
pip3 install --upgrade pip
pip3 install pandas pymmwr click requests urllib3 selenium webdriver-manager python-dateutil pyyaml numpy
pip3 install git+https://github.com/reichlab/zoltpy/
```
5. Validate with `python3 code/validation/test-formatting.py`


## Current Validation checks

Validation of data in the [data-processed](https://github.com/reichlab/covid19-forecast-hub/tree/master/data-processed) directory is performed by the function [test-formatting.py](https://github.com/reichlab/covid19-forecast-hub/blob/master/code/validation/test-formatting.py) using the [zoltpy](https://github.com/reichlab/zoltpy) function [validate_quantile_csv_file()](https://github.com/reichlab/zoltpy/blob/master/zoltpy/quantile.py). That function does these checks:

1. **metadata** checks (In progress)
    - metadata file must have proper [yaml format](https://docs.ansible.com/ansible/latest/reference_appendices/YAMLSyntax.html)
    - metadata must include `team_name`,`team_abbr`, `model_name`, `model_abbr`, `methods`
    - `team_name` needs to be distinct from any already existing `team_name`
    - `team_abbr` needs to be distinct from any already existing `team_abbr`
    - `model_name` needs to be distinct from any already existing `model_name`
    - `model_abbr` needs to be distinct from any already existing `model_abbr`
    - `methods` is under 200 characters
    - `forecast_startdate` is date
    - `this_model_is_an_ensemble` and `this_model_is_unconditional` are lowercase boolean

1. **forecast** checks
    - header must include `location`, `target`, `type`, `quantile`, `value` (required for zoltpy) and `forecast_date`, `target_end_date`
    - each row must have the same number of columns as header
    - `location` must be in [locations.csv](https://github.com/reichlab/covid19-forecast-hub/blob/master/data-locations/locations.csv)
    - `target` must be in 
        ```r
        paste(0:130, "day ahead inc death")
        paste(0:130, "day ahead cum death")
        paste(1:20,  "wk ahead inc death")
        paste(1:20,  "wk ahead cum death")
        paste(0:130, "day ahead inc hosp")
        ```
    - the # in "# day ahead" or "# week ahead" must be integers (redundant)
    - `forecast_date` and `target_end_date` must be in YYYY-MM-DD format
    - `quantile` must be in 
        ```r
        c(0.01, 0.025, seq(0.05, 0.95, by = 0.05), 0.975, 0.99)
        ```
    - checks `quantile` must be an int or float in [0, 1]
    - checks `value` must be an int or float

1. validates date alignment as documented in the issue [add additional validations](https://github.com/reichlab/covid19-forecast-hub/issues/56)

1. validates quantiles and values (i.e,. at the prediction level):
    - checks that entries in `value` must be non-decreasing as quantiles increase
    - checks that elements in the `quantile` are unique

1. validates quantiles as a group:
    - there must be exactly one point prediction for each `location/target` pair
