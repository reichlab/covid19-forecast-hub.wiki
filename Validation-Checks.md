# Validation checks

Validation of data in the [data-processed](https://github.com/reichlab/covid19-forecast-hub/tree/master/data-processed) directory is performed by the function [test-formatting.py](https://github.com/reichlab/covid19-forecast-hub/blob/master/code/validation/test-formatting.py) using the [zoltpy](https://github.com/reichlab/zoltpy) function [validate_quantile_csv_file()](https://github.com/reichlab/zoltpy/blob/master/zoltpy/quantile.py). That function does these checks:

- validates header (checks for required columns)
- validates csv rows at the row level:
    - checks each row has same # cells as header
    - validates location as FIPS code: '01' through '95', and 'US'
    - validates target name
    - validates quantiles and values as numbers
- validates quantiles as a group:
    - checks for more than one point value for the same target_name, location_fips
    - checks the number of elements in the `quantile` and `value` vectors should be identical
    - checks the data type of the `quantile` column (int or float)
    - checks entries in the `quantile` column must be numbers in [0, 1]
    - checks that elements in the `quantile` are unique
    - checks that the data format of the `value` column (int or float)
    - checks that entries in `value` must be non-decreasing as quantiles increase
