# Assignment 02 · Data Visualization with Python

CISC7204 coursework by Zhao Wei. The five lab modules progress from data preparation and static charts to geospatial visualization and interactive dashboards. The sixth part is the Pair 04 revised project, which applies these skills to U.S. payroll employment recovery.

## 01 · Data preparation and introductory charts

- **Lab 01.** Use pandas to explore immigration to Canada from 1980 to 2013. Select rows and years, filter records, sort countries by total arrivals, and prepare the dataset for plotting.
- **Lab 02.** Plot immigration trends over time with Matplotlib. Reshape the data so years form the horizontal axis, then compare country series with line charts.

[Module 01 notebooks](CISC7204%20Assgn02%20Module%2001/Notebooks/)

## 02 · Choosing and customizing chart types

- **Lab 01.** Compare immigration trends, distributions, and country totals with area plots, histograms, and bar charts.
- **Lab 02.** Use pie charts and box plots to examine composition and spread, scatter plots to explore relationships, and bubble plots to compare trends with an additional size variable.
- **Lab 03.** Build charts directly with Matplotlib and control markers, axis limits, labels, legends, and grid lines. Examples include immigration from Haiti and comparisons of countries with the smallest totals.

[Module 02 notebooks](CISC7204%20Assgn02%20Module%2002/Notebooks/)

## 03 · Advanced graphics and geospatial visualization

- **Lab 01.** Build waffle charts and word clouds from immigration data, then use Seaborn to explore categorical comparisons and fit regression lines to plotted observations.
- **Lab 02.** Map San Francisco police incidents with Folium markers and clusters. Use a country-boundary GeoJSON file to display Canadian immigration totals as a choropleth.

[Module 03 notebooks](CISC7204%20Assgn02%20Module%2003/Notebooks/)

## 04 · Plotly charts and Dash dashboards

- **Lab 01.** Create interactive figures with Plotly Express and Graph Objects, then apply them to airline data.
- **Labs 02–03.** Build a Dash layout and add callbacks that redraw monthly delay trends or destination-state flight counts when the user selects a year or airline.
- **Lab 04.** Assemble a dashboard with multiple charts for delay categories such as carrier, weather, air traffic system, and security delays.

[Module 04 lab folders](CISC7204%20Assgn02%20Module%2004/)

## 05 · Applied visualization projects

- **Practice.** Analyze Australian wildfire activity by year, month, and region. The notebook explores estimated fire area, brightness, and vegetation-fire detections. The Dash app filters the charts by region and year.
- **Final.** Compare automobile sales during recession and non-recession periods. The notebook examines vehicle type, GDP, seasonality, consumer confidence, advertising expenditure, and unemployment. The Dash app provides yearly and recession-period views.

[Practice files](CISC7204%20Assgn02%20Module%2005/Practice/) · [Final project files](CISC7204%20Assgn02%20Module%2005/Final/)

## 06 · Pair 04 revised project — U.S. payroll employment recovery

The project combines BLS national and state payroll series with the FRED national total for January 2019–April 2023. The notebook checks coverage, duplicate observations, and consistency between series before comparing the recovery across industries and states in a four-panel figure and an interactive map.

National nonfarm employment exceeded its pre-shock peak by April 2023, but the recovery varied across industries and states. Construction and professional and business services were among the strongest sector recoveries. Payroll employment counts jobs, and the source series can differ in seasonal adjustment and be revised.

[Project and run instructions](CISC7204-Assgn02-Pair04-RevisedProjectProposal/) · [Analysis notebook](CISC7204-Assgn02-Pair04-RevisedProjectProposal/CISC7204-Assgn02-Pair04-Analysis.ipynb) · [Final figure](CISC7204-Assgn02-Pair04-RevisedProjectProposal/Results/final_visual.png) · [Data quality report](CISC7204-Assgn02-Pair04-RevisedProjectProposal/Results/data_quality_report.json)

## Running the coursework

- Open the `.ipynb` files in Jupyter and run them from their lab folders. Follow the imports and data paths in each notebook. Some datasets are provided through the course or downloaded from a URL in the code.
- Run the Dash scripts with Python from their own lab folders and open the local URL printed by the app.
- For the Pair 04 project, follow its README to install dependencies and add the state boundaries file to `Data/`. The three payroll CSVs are included.
