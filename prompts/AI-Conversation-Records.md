# CHATGPT prompts – ESPM 157 Final Project

**Anjana Niranjanan | ESPM 157 | Fall 2026**

**Project:** Beyond the Flames: Wildfires and Air Quality in Southern California (2015–2025)

## About this record

This document goes into the prompts used to craft Anjana's project. 

## 1. Notebook organization and data analysis

**Anjana:** what order should the code cells go in?

**ChatGPT:** Start with imports and data loading, then process wildfire and PM2.5 data separately. Follow with annual trends, the Orange County October 2020 case study, correlation analysis, and mapping. Keep explanatory Markdown between analytical sections.

## 2. Wildfire perimeter analysis

**Anjana:** how do we calculate the total acres burned for each year in the five counties?

**ChatGPT:** Clip the CAL FIRE perimeter geometries to the study region, group by year, and union the geometries before calculating area so overlapping perimeters are not counted twice. Use an appropriate projected coordinate system for area calculations. Convert square meters to acres by dividing by 4046.8564224.

## 3. Air quality data

**Anjana:** how do we compare the PM2.5 data with the wildfire data?

**ChatGPT:** Filter EPA AirData to the study counties and years, aggregate the measurements by year, and merge the annual air quality and wildfire summaries using the year column. Keep the aggregation method consistent and distinguish annual averages from short-term pollution peaks.

## 4. Visualizations and correlation

**Anjana:** what plots should we use to compare the two?

**ChatGPT:** Use annual trend charts for wildfire acreage and PM2.5, plus a scatterplot for their relationship. Correlation describes association, not causation; annual aggregation can obscure individual wildfire events.

## 5. October 2020 case study

**Anjana:** how do i look at orange county specifically in october 2020?

**ChatGPT:** Filter the air quality data to Orange County and October 2020, and examine daily measurements around the October 26 wildfire event. The case study can provide context that is not visible in annual regional averages.

## 6. Notebook execution and formatting

**Anjana:** how do i make sure the whole notebook works?

**ChatGPT:** Restart the kernel and run all cells in order. Check that each variable is defined before use, data files are accessible, and all expected plots render. Keep the dependencies listed in requirements.txt.

**Anjana:** how do i make the section headers the same size?

**ChatGPT:** Use the same Markdown heading level for sections at the same hierarchy, for example `## Key Findings` and `## Connecting My Data to My Personal Experience`.

## 7. Website and dashboard

**Anjana:** how can we make the dashboard interactive?

**ChatGPT:** Implement a separate HTML dashboard with Chart.js, year-range filters, a wildfire metric selector, annual trend charts, a scatterplot, an Orange County case study, year comparisons, and a filtered CSV download. Use the notebook's aggregated results rather than representing the dashboard as live monitoring. AI assistance included generating the dashboard HTML and JavaScript.

## 8. Deployment debugging

**Anjana:** why is the dashboard link not working?

**ChatGPT:** Check the filename in the repository against the link. A file named `dashboard (2).html` will not resolve at `dashboard.html`. Use the intended filename and ensure the website and dashboard link to each other.

**Anjana:** how do i check if everything is published?

**ChatGPT:** Check the GitHub Actions notebook validation and site deployment workflows, then open the published website and dashboard URLs to verify they load.

## Additional notebook code walkthrough

**Anjana:** why do we need STATEFP too?

**ChatGPT:** County names can repeat across states. Filter `STATEFP == "06"` before selecting the five county names.

**Anjana:** how do i check which counties i got?

**ChatGPT:** Display `socal[["NAME", "GEOID"]]` and verify that the five intended counties appear.

**Anjana:** why are we looping through the years?

**ChatGPT:** The ArcGIS query retrieves object IDs for each year from 2015 through 2025, using `range(2015, 2026)`.

**Anjana:** why 25 at a time?

**ChatGPT:** The notebook requests geometry in batches of 25 IDs to keep individual requests smaller. `raise_for_status()` checks for HTTP failures.

**Anjana:** how do i check if all years loaded?

**ChatGPT:** Use `fires.groupby("YEAR_").agg(records=("OBJECTID", "size"), unique_records=("OBJECTID", "nunique"))` and reindex to the expected years.

**Anjana:** why change the crs?

**ChatGPT:** EPSG:3310 is a California Albers projection with meter-based coordinates. It is appropriate for calculating area, unlike longitude and latitude in degrees.

**Anjana:** what does overlay do here?

**ChatGPT:** `gpd.overlay(..., how="intersection")` keeps only the portions of fire geometries inside the selected counties.

**Anjana:** why not just count the rows?

**ChatGPT:** A fire crossing a county boundary can produce multiple rows. Use `OBJECTID.nunique()` for the recorded fire count.

**Anjana:** what is dissolve doing?

**ChatGPT:** `socal_fires.dissolve(by="YEAR_")` unions the geometries for each year before calculating acreage, avoiding overlapping area being counted twice.

**Anjana:** how do i highlight 2020 on the graph?

**ChatGPT:** Map fill to `YEAR_ == 2020` in `geom_col` and use `scale_fill_manual` for the two colors.

**Anjana:** how do i put county names on the map?

**ChatGPT:** Use each county geometry’s `representative_point()` and pass its coordinates to `ax.annotate`.

**Anjana:** can pandas read the zip directly?

**ChatGPT:** Yes. The EPA loop uses `pd.read_csv(url, compression="zip", low_memory=False)`.

**Anjana:** what are the county codes?

**ChatGPT:** The notebook filters California state code 6 and county codes 37, 59, 65, 71 and 73.

**Anjana:** how do i save the data locally?

**ChatGPT:** Create the `data` directory with `Path("data").mkdir(exist_ok=True)`, then use `to_csv` for PM2.5 and `to_file` with the GPKG driver for spatial data.

**Anjana:** how do i get the year from the date?

**ChatGPT:** Convert `Date Local` with `pd.to_datetime`, then use `.dt.year`.

**Anjana:** what about missing values?

**ChatGPT:** Use `dropna(subset=["Arithmetic Mean"])` before aggregation and inspect the measurement units with `value_counts()`.

**Anjana:** why group by site first?

**ChatGPT:** Average records by county, site and day first, then average across sites for each county-day. This reduces unequal weighting from repeated site-day records.

**Anjana:** how do i get one value per year?

**ChatGPT:** Group county daily data by county and year, then average the county annual values by `YEAR_` for the regional series.

**Anjana:** how do i make each county a different color?

**ChatGPT:** Map `color="County Name"` in plotnine and supply the five colors through `scale_color_manual`.

**Anjana:** how do i combine the two tables?

**ChatGPT:** Use `annual_fires.merge(annual_pm25, on="YEAR_", how="inner")`. Check the resulting years because an inner join drops unmatched rows.

**Anjana:** how do i label the points with years?

**ChatGPT:** Add `geom_text(aes(label="YEAR_"), nudge_y=0.2)` to the scatterplot.

**Anjana:** how do i get the correlation numbers?

**ChatGPT:** Select `fire_count`, `total_acres` and `mean_pm25`, then call `.corr()` and `.round(3)`.

**Anjana:** how do i turn that into a heatmap?

**ChatGPT:** Reset the correlation matrix index and use `melt` to get one row per variable pair. Plot with `geom_tile` and a diverging color scale from -1 to 1.

**Anjana:** how do i only show october and november?

**ChatGPT:** Filter `orange_2020` using `orange_2020["Date Local"].dt.month.isin([10, 11])`.

**Anjana:** how do i add a line for october 26?

**ChatGPT:** Use `geom_vline(xintercept=pd.Timestamp("2020-10-26"), linetype="dashed")`.

**Anjana:** how do i compare two weeks before and after?

**ChatGPT:** Use `pd.Timedelta(days=14)` around October 26. The notebook excludes October 26 from the before period and includes it in the second period.

**Anjana:** how do i check if both periods have data?

**ChatGPT:** Compare `len(before)` and `len(after)` and calculate the mean and maximum of `Arithmetic Mean` for each period.

**Anjana:** what if a variable isnt defined when i run a cell?

**ChatGPT:** Run the earlier cell that creates it, or restart the kernel and run the notebook from the top. This is a general troubleshooting check, not a verified historical error.

**Anjana:** what if the dates dont work with dt?

**ChatGPT:** Check the dtype and convert with `pd.to_datetime` first. This is a general debugging example.

**Anjana:** how do i check if the notebook has everything it needs?

**ChatGPT:** Check the imports against requirements.txt and run all cells in a fresh kernel. Remote data downloads also require network access.

