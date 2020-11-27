This page is a step-by-step guide to add a new target to the hub.

### 1. Data Validation.   
- Make sure the targets can be accepted with the PR validation script [here](https://github.com/reichlab/covid19-forecast-hub/blob/master/code/validation/test_formatting.py).
- Also check if any new metadata checks need to be added [here](https://github.com/reichlab/covid19-forecast-hub/blob/1de24b8234a8df806ce7ffa6e50c17d631501fbd/code/validation/validation_functions/metadata.py#L141).  

### 2. Zoltar integration 
Once we have the PR validation script setup, we need to make sure it can be uploaded to Zoltar.
- Make sure you add the new targets to the `COVID_TARGETS` variable in [this](https://github.com/reichlab/zoltpy/blob/master/zoltpy/covid19.py#L51) file in zoltpy.
- If there are more quantiles to be added for the new target, you can add it [here](https://github.com/reichlab/zoltpy/blob/master/zoltpy/covid19.py#L67).  

### 3. Ground truth data. 
If the new target has to be added to the visualization, the ground truth data should be recorded. Otherwise, you ignore this step.  
- You can add the code for creating the truth to the existing script in the [get-truth-data.py](https://github.com/reichlab/covid19-forecast-hub/blob/master/data-truth/get-truth-data.py).  

### 4. Visualization  
If the new target should be added to the visualization, follow this step. This step is not required if it isn't being added to the visualization.  
- Add the target to the `target_cats` list in [meta.js](https://github.com/reichlab/covid19-forecast-hub/blob/master/visualization/scripts/modules/meta.js#L29). 
- Update the `covid-csv-tools` package to handle the new target. Specifically, update the `parseCsv` method in [csv.js](https://github.com/reichlab/covid19-forecast-hub/blob/master/visualization/vis-master/covid-csv-tools/dist/csv.js#L46).
- Also add the target id mappings in the [meta.js](https://github.com/reichlab/covid19-forecast-hub/blob/master/visualization/vis-master/covid-csv-tools/dist/meta.js#L59) file in the `covid-csv-tools` package. This file is _different_ from the `meta.js` file in the first step.
- Finally, add the target to the `SEASONS` variable in [parse.js](https://github.com/reichlab/covid19-forecast-hub/blob/master/visualization/vis-master/scripts/parse.js#L24). This should be the same name as the directory name used to save the truth data. 
- Link the JSON data files generated to the visualization in [data.js](https://github.com/reichlab/covid19-forecast-hub/blob/master/visualization/vis-master/src/store/data.js#L11) and add it to the `export` [here](https://github.com/reichlab/covid19-forecast-hub/blob/master/visualization/vis-master/src/store/data.js#L55) 
- Add the data to the initialization script in [actions.js](https://github.com/reichlab/covid19-forecast-hub/blob/master/visualization/vis-master/src/store/actions.js#L17).    

### Example
See [this PR](https://github.com/reichlab/covid19-forecast-hub/pull/1534) for a reference to how to add a new target to the visualization. 