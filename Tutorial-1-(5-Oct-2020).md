Data Source: https://ourworldindata.org/coronavirus
Codebook: https://github.com/owid/covid-19-data/blob/master/public/data/owid-covid-codebook.csv

Download: https://github.com/owid/covid-19-data/tree/master/public/data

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

### Bar chart: Compare overall deaths per European country as bar chart
Calculated Field: "Above avg sum of new deaths" `sum([New Deaths])>WINDOW_AVG(SUM([New Deaths]))`