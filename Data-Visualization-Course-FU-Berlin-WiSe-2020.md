### [Tutorial 1, 5 Oct 2020](tutorial-1/index)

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

## Links for the lecture on 5 Oct 2020

Official course website: https://www.mi.fu-berlin.de/en/inf/groups/hcc/teaching/winter_term_2020_21/course_data_visualization.html

Whiteboard page: https://mycampus.imp.fu-berlin.de/portal/directtool/8b2ff7d3-4865-4f5c-af57-3d7fd6a6e98e/

John Snow's Map: http://yalemaps.maps.arcgis.com/apps/PublicInformation/index.html?appid=d7deb67f810d46dfacb80ff80ac224e9 

### Video: Hans Rosling: 200 years in 4 minutes

Watch the video: https://www.youtube.com/watch?v=Z8t4k0Q8e8Y

Answer the following questions:

1. What information does the the visualization ("Gapminder") represent and how?
* 2d scatter plot
* x-axis: median income in USD
* y-axis: lifespan in years
* bubble size: population
* animation: time in years

2. What happened in the second half of the 20st century?
* Former colonies that became independent got “healthier”
* 70s: countries in Asia and Latin America started to catch up

3. How is the situation in 2009?
* Overall, health & richness were higher for all countries
* Most countries are in the middle range of health & richness
* But huge differences

4. What does Rosling show with the example of Shanghai?
* Shanghai omparable health & wealth as Italy
* Averages of large countries can be misleading

5. After Rosling, what is the main learning over 200 years?
* Huge gap between the West and the rest is closing
* “Everyone can make it to the healthy, wealthy corner”


6. What did you learn from the animated visualization? Do you see this visualization as a valuable source of information?
* Correlation between income and health
* "Bubble" visualization shows the impact on population well
* Animation shows change, but you can also look at snapshot for every year
* Vis is quite limited to the exact point he wants to make (one perspective)
