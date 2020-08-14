The COVID-19 Forecast Hub has developed a weekly report that summarizes aspects of the most recent forecast. The [code to generate the report](https://github.com/reichlab/covid19-forecast-hub/blob/master/code/reports/weekly-report.Rmd) is public and the [reports are listed on the Hub website](https://covid19forecasthub.org/doc/reports/). The process for updating the weekly report is as follows:

1. Confirm that the COVIDhub-ensemble model has been run for the week, uploaded to GitHub, and [added to Zoltar](https://zoltardata.com/model/159).
1. Navigate to the `code/reports/` directory of the covid19-forecast-hub repo in RStudio and run the following command: `rmarkdown::render(input="weekly-report.Rmd", output_file=paste0(Sys.Date(), "-weekly-report.html"))`.
1. Commit the resulting HTML file and either push to master or submit a PR to add it to the main `covid19-forecast-hub` repository.
1. Copy the resulting HTML file to `covid19-forecast-hub-web/reports/` directory.
1. Add a link to the HTML file on the [reports index page](https://github.com/reichlab/covid19-forecast-hub-web/blob/master/doc/reports/index.md).
1. Run the web deployment script by following [these instructions](https://github.com/reichlab/covid19-forecast-hub-web#build-the-site-and-deploy-on-github-pages).