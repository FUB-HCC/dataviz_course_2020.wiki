## Tableau hands-on

Data Source: https://ourworldindata.org/coronavirus

Codebook: https://github.com/owid/covid-19-data/blob/master/public/data/owid-covid-codebook.csv

Download: https://github.com/owid/covid-19-data/tree/master/public/data

Project file: https://box.fu-berlin.de/s/CeFr46cMDpMBfdx

1. Average COVID-19 cases vs. population density
* Location -> Filters: exclude world
* Population Density -> Columns, AVG
* New Cases Per Million -> Rows, AVG
* Exclude “World”: right click on symbol, "exclude"
* Continent -> Marks “Color”
* Use filled circles: Marks | Shape -> fill
* Limit to biggest countries: Population -> filter AVG > 5000000

2. Who has tested most on Sep 15?
* "New tests per thousand" -> Change data type -> Number (decimal) -> Convert to Measure
* "New tests per thousand" -> Row
* "Date" -> Filters -> Range of Dates -> 15.09.20 to 15.09.20
* "Location" -> Columns
* "Show me": choose treemaps

3. Total cases worldwide map
* Right click on "Location" -> Geographic Role -> Country/Region
* "Population" -> Columns
* "New cases per Million" -> Marks/Color

## Homework for tomorrow afternoon
### Collect ideas for your project
 Think about a question concerning the COVID-19 dataset: 
* Try to answer the questions from the framework by Munzner (Why? Why? How?) 
* Think about an appropriate combination of data to support the tasks
* Create chart(s) in Tableau
* How can you abstract the data for the tasks you have in mind?
* Pay attention to missing data (e.g. null values)


This should be the start to develop your project.

Some more datasets:

https://cmu-delphi.github.io/delphi-epidata/api/README.html
Symptom data for the US

https://worldhealthorg.shinyapps.io/covid/
WHO data

https://www.ecdc.europa.eu/en/publications-data/sources-worldwide-data-covid-19
ECDC worldwide

https://www.ecdc.europa.eu/en/publications-data/sources-eueea-and-uk-regional-data-covid-19
EU/UK


