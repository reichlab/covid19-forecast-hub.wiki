## Deploying the Interactive Visualization
1. [Build the visualization locally](https://github.com/reichlab/covid19-forecast-hub/wiki/Building-the-Visualization-Locally)
2. [Check the local build](https://github.com/reichlab/covid19-forecast-hub/wiki/Building-the-Visualization-Locally#step-1-building-locally) of the visualization 
3. Push new visualization to master
```
# cd to root of repo
git add .
git commit -m "update local visualization"
git push
```
4. Checkout the deployment branch
```
git checkout gh-pages
```
5. Pull the `./visualization/vis-master/dist` visualization build to the gh-pages branch **follow these commands exactly. You cannot use git pull**. This will add your new visualization files to `./visualization/vis-master/dist` and then you will copy those files to the root directory for deployment.
```
git fetch origin master
rm -rf ./* # remove all current contents of the folder
git checkout origin/master  -- ./visualization/vis-master/dist
cd ./visualization/vis-master
cp -r ./dist/* ../../
cd ../..
rm -rf ./visualization # remove the visualization folder here as it is not needed!
```
6. check the visualization on github pages. THIS WILL be the visualization that is deployed, so make sure it's working!
```
cd ../../ # root directory
python3 -m http.server
```
7. Push the new visualization to the `gh-pages` branch
```
# in the root of the gh-pages branch
git add .
git commit -m "Deploy visualization"
git push
```
8. Switch back to the master branch. Do not make any other changes on the gh-pages branch.
```
git checkout master
```