* [Building Locally](#building-locally)
* [Viewing Locally](#viewing-locally)

<a href = "https://reichlab.io/covid19-forecast-hub/">
 <img src="https://github.com/reichlab/covid19-forecast-hub/blob/master/visualization/vis-master/chart.png" width="500" alt="chart">
</a>

## About
The interactive visualization was based on [d3-foresight](https://github.com/reichlab/d3-foresight) a [D3.js](https://d3js.org/) package built by the Reich Lab. Some custom package configurations were made and the adapted d3-foresight package is called [covid-d3-foresight](https://github.com/reichlab/covid19-forecast-hub/tree/master/visualization/vis-master/covid-d3-foresight).

## Building locally
```
cd ./visualization
bash ./0-init-vis.sh

# if on mac
bash ./2-mac-build-vis.sh

# if on linux
bash ./1-patch-vis.sh
bash ./2-build-vis.sh
```

## Viewing locally 
If you have Python 2.x:
```
cd ./visualization/vis-master/dist
python -m SimpleHTTPServer
```

If you have Python 3.x:
```
cd ./visualization/vis-master/dist
python3 -m http.server
```