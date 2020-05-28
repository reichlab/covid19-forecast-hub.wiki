The visualization can be [built with these commands](https://github.com/reichlab/covid19-forecast-hub/wiki/Building-the-Visualization-Locally#step-1-building-locally). This page will do a deeper-dive into the visualization build code. 

## 1. `bash ./0-init-vis.sh`
```
yarn
```
We use both `npm` and `yarn` for package dependencies. Converting all package management to one method (most likely `yarn`) is a good future task to look into. The first line ensures yarn packages are installed:
```
yarn run test
```
Then, the testing script above, which can be found in [./visualization/scripts/test-data.js](https://github.com/reichlab/covid19-forecast-hub/blob/master/visualization/scripts/test-data.js), is run. This script iterates through every metadata file and checks if the metadata files are present and readable. This test is somewhat redundant, because we already have these validation checks in place. However, validation checks use `pyyaml` and this script double check readability with `js-yaml`. Note that this script is the same as `mocha ./scripts/test-data.js -R min`. 
```
yarn run parse-data
```
This script begins the data wrangling process to reformat forecasts to the visualization JSON. It creates a new `./data` folder in the `./visualization` directory. In the `./data` directory, there are two sub directories: `Cumulative Deaths` and `Incident Deaths`. The contents of directories are identical (for now). Each directory has a bunch of folders with different models. The name format for the model folders is `TeamAbbr-ModelAbbr` found directly in the model's metadata. The `metadata.txt` contains each model's `name` (full name), `description` (from `methods` in the metadata file), and `url`. The forecasts for each model are named in the format `YYYYEW.csv` where `YYYY` is forecast year and `EW` is the current [epidemiological week](https://wwwn.cdc.gov/nndss/document/MMWR_Week_overview.pdf). All renaming is executed automatically with this script. 
```
# Remove CU-models except select
rm -r ./data/Cumulative\ Deaths/CU-nointerv
rm -r ./data/Incident\ Deaths/CU-nointerv
rm -r ./data/Cumulative\ Deaths/CU-60-contact
rm -r ./data/Incident\ Deaths/CU-60-contact
rm -r ./data/Cumulative\ Deaths/CU-70-contact
rm -r ....
```
This part of the script determines which models are **excluded** from the visualization. Models can be excluded from the Cumulative Deaths visualization, Incident Deaths visualization, or both. To exclude a new model, simply find the model directory path in the `./visualization/data` folder and add this remove function. Note, if the model is renamed or deleted from the `./data-processed` folder, this will give an error. Therefore, it is [important to do this more programmatically in the future perhaps with these fields in the metadata](https://github.com/reichlab/covid19-forecast-hub/issues/349).
```
python3 ./scripts/convert-forecasts.py
```
[This script](https://github.com/reichlab/covid19-forecast-hub/blob/master/visualization/scripts/convert-forecasts.py) loops through all of the forecasts in the `./visualization/data` directory and converts them into the proper `csv` format for the visualization. The script filters out locations that are not able to be visualized, filters out unneeded targets, includes only the 50% and 95% confidence intervals (quantiles: `0.025`, `0.25`, `0.75`, `0.975`), renames, and reorders the columns.
```
# Get truth data
cd ../data-truth
python3 ./get-truth-data.py
cd ../visualization
```
[This script](https://github.com/reichlab/covid19-forecast-hub/blob/master/data-truth/get-truth-data.py) gets the [truth data from JHU csv](https://github.com/CSSEGISandData/COVID-19/blob/master/csse_covid_19_data/csse_covid_19_time_series/time_series_covid19_deaths_US.csv). More information on this script can be found [here](https://github.com/reichlab/covid19-forecast-hub/wiki/Truth-Data#visualization-truth-data).
```
# Replace already present data
rm -rf ./vis-master/data
mv ./data ./vis-master
```
This script replaces the `./vis-master/data` directory with the new data in `./visualization/data`. All other visualization code will be executed in `./vis-master`.
```
cd ./vis-master
npm install # install ./vis-master yarn dependencies
yarn # install ./vis-master npm dependencies
```
This installs dependencies in `./vis-master`
```
yarn run parse # Parse visualization data to json
```
This script ultimately parses through the `./vis-master/data` to create [these visualization data](https://github.com/reichlab/covid19-forecast-hub/tree/master/visualization/vis-master/src/assets/data) These JSONs are the data that are rendered in the D3 visualization. Here are the high-level steps of this script:
1. [./vis-master/scripts/parse.js](https://github.com/reichlab/covid19-forecast-hub/blob/master/visualization/vis-master/scripts/parse.js) is executed
    * creates `./src/assets/data/metadata.json` which is used to configure the visualization config. It is not pushed to github.
1. [node scripts/parse-season.js Cumulative Deaths](https://github.com/reichlab/covid19-forecast-hub/blob/master/visualization/vis-master/scripts/parse-season.js) is executed
    * creates [./vis-master/src/assets/data/season-latest.json](https://github.com/reichlab/covid19-forecast-hub/blob/master/visualization/vis-master/src/assets/data/season-latest.json)
        * This combines the [Cumulative Deaths truth data](https://github.com/reichlab/covid19-forecast-hub/blob/master/visualization/vis-master/covid-csv-tools/dist/truth/Cumulative%20Deaths.json) with the Cumulative Death forecasts in `./vis-master/data/Cumulative-Deaths`.
        * `parse-season.js` uses an adapted  JavaScript Library called [covid-csv-tools](https://github.com/reichlab/covid19-forecast-hub/tree/master/visualization/vis-master/covid-csv-tools) to do much of it's data processing. Much of that data processing script can be found in [csv.js](https://github.com/reichlab/covid19-forecast-hub/blob/master/visualization/vis-master/covid-csv-tools/dist/csv.js)
1. [node scripts/parse-season.js Incident Deaths](https://github.com/reichlab/covid19-forecast-hub/blob/master/visualization/vis-master/scripts/parse-season.js) is executed.
     * creates [./vis-master/src/assets/data/season-Incident Deaths.json](https://github.com/reichlab/covid19-forecast-hub/blob/master/visualization/vis-master/src/assets/data/season-Incident%20Deaths.json)
     * follows the same process as step 2
1. The visualization is now ready to view locally. This is the end of `bash ./0-init-vis.sh`.

## 2. `bash ./2-mac-build-vis.sh`
This script is much simpler. It does some last formatting updates, and then builds the visualization with web pack. Thankfully, this script never fails if `bash ./0-init-vis.sh` runs correctly with the proper data.
```
# Change branding and metadata of website
cp ./config.yaml ./vis-master/config.yaml
```
This script changes some of the branding on the website, for example the website title and description.
```
# Clean footer
sed -i "" '/.modal#dis/,/footer.modal-card/d' ./src/components/Foot.vue
sed -ni "" '/and dis/{s/.*//;x;d;};x;p;${x;p;}' ./src/components/Foot.vue
sed -i "" '/let showModa/,/})$/d' ./src/components/Foot.vue

# Clean navbar
sed -i "" '/a($/,/logo")$/d' ./src/components/Navbar.vue
sed -i "" '/padding-left/,/border-left-width/d' ./src/components/Navbar.vue
sed -i "" '/href="branding.tweetUrl"/,/span Tweet/d' ./src/components/Navbar.vue
sed -i "" 's/span.brand.title-text {{ branding.title }}/a.brand.title-text(v-bind:href="branding.parentUrl") {{ branding.title }}/'\
    ./src/components/Navbar.vue
```
These scripts make minor updates to the footer and navbar of the visualization.
```
yarn run build
```
This builds the website with `node --max_old_space_size=6000 build/build.js`. This build bundles scripts with [webpack](https://webpack.js.org/). The final visulization files are all in `./vis-master/dist`. You can locally host the site by navigating to this directory and running a localhost server of your choice (I like using [live-server](https://www.google.com/search?q=live-server&oq=live-server&aqs=chrome..69i57j69i59j69i60.1260j0j7&sourceid=chrome&ie=UTF-8)).

## Debugging the Visualization