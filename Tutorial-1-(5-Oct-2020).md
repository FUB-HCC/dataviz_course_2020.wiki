Data Source: https://ourworldindata.org/coronavirus

Codebook: https://github.com/owid/covid-19-data/blob/master/public/data/owid-covid-codebook.csv

Download: https://github.com/owid/covid-19-data/tree/master/public/data

Project file: https://box.fu-berlin.de/s/AdkbnnsqekpRDpF

### Line Chart: Worldwide trend of total COVID-19 cases
* Download data: https://github.com/owid/covid-19-data/tree/master/public/data
* Tableau: Load data (CSV -> Text file) 
* Data Source: Show fields
* Select “Sheet 1”
* “Date” -> Columns, “Exact Date”
* “Total Cases” -> Rows
* Line Chart
* Analytics -> Trend Line, Average Line, linear


### Line Chart: Compare new cases in Germany, France, Austria, Netherlands
New sheet: Compare new cases in Germany, France, Austria, Netherlands!
* If we compare countries, we need to take relative values -> "New Cases Smoothed Per Million"
* Location -> Filters: Germany
* Location -> color
* Edit axis: logarithmic

Name sheet: “new cases / country

### Bar chart: Compare overall deaths per European country as bar chart
* Location -> Rows
* New deaths -> columns
* Filters: Continent: Europe
* Filters: New Deaths > 1780 (range)
* Analytics -> Average line -> Table
* Calculated Field: "Above avg sum of new deaths" `sum([New Deaths])>WINDOW_AVG(SUM([New Deaths]))`
* Drag Calculated field to color mark
* Analytics -> Average line -> Table
* Sort axis: Field -> SUM(New Deaths)
* Headline: Total deaths per Country
