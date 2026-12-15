# Beyond the Flames: Wildfires and Air Quality in Southern California

**Team:** Anjana Niranjanan (worked individually)

## Research Question and Motivation

How has wildfire activity in Southern California changed between 2015 and 2025, and what is its relationship with regional air quality?

In October of 2020, a massive wildfire broke out in Orange County and spread to the very mountains behind my neighborhood. Since then, I have always wanted to further explore the environmental impacts of wildfires beyond the immediate destruction they cause. Something that particularly interests me is how wildfires can affect communities that are not directly within the fire perimeter through changes in air quality. Given how frequently wildfires occur in Southern California and my personal connection to the region, I wanted to use this project as an opportunity to better understand these impacts.

This project will focus on Los Angeles, Orange, Riverside, San Bernardino, and San Diego counties, examining historical wildfire activity and its relationship with fine particulate matter (PM2.5) concentrations over time.

## Data Sources

- [CAL FIRE Historical Fire Perimeters](https://services.arcgis.com/V6ZHFr6zdgNZuVG0/ArcGIS/rest/services/California_Fire_Perimeters/FeatureServer): Historical wildfire boundaries, geographic locations, and acreage burned.
- [EPA Air Quality System](https://aqs.epa.gov/aqsweb/airdata/download_files.html): Daily PM2.5 measurements to examine historical and seasonal changes in air quality. [Direct data file for 2025](https://aqs.epa.gov/aqsweb/airdata/daily_88101_2025.zip).
- [U.S. Census Bureau County Boundaries](https://www2.census.gov/geo/tiger/GENZ2024/shp/cb_2024_us_county_500k.zip): Geographic boundaries for spatial analysis across the five Southern California counties.

## Analysis Tasks

1. Examine how wildfire frequency and total acreage burned have changed across Southern California between 2015 and 2025.
2. Compare PM2.5 concentrations across the five counties to identify seasonal trends and periods of particularly poor air quality, including October 2020.
3. Investigate the relationship between wildfire activity and elevated PM2.5 concentrations, including how this relationship varies geographically and over time.

## Optional Elements

- **B. Vector Data:** Perform spatial operations using historical wildfire perimeters and county boundaries to examine the geographic distribution of wildfire activity.
- **D. Interactive Maps:** Use `leafmap.maplibregl` to visualize wildfire perimeters and regional air quality patterns.
- **G. Web Page:** Publish a website through GitHub Pages that communicates the research question, main findings, and visualizations.
- **H. Dashboard or App:** Develop an interactive dashboard that allows readers to explore wildfire activity and air quality across different counties and years.

## Presentation

The analysis will be conducted in a Jupyter Notebook using the tools covered throughout the semester, including `pandas`, `geopandas`, `plotnine`, and `leafmap`.

I also plan to develop a website that tells the story of wildfire impacts beyond the fire perimeter, combining a few meaningful visualizations with concise explanations and an interactive component. Rather than presenting wildfire activity and air quality as separate environmental issues, I want to explore how they relate to one another and communicate what these findings could mean for communities across Southern California. I will also discuss the limitations of the analysis, particularly when distinguishing associations from direct causal relationships.
