# Beyond the Flames
### Wildfires and Air Quality in Southern California, 2015–2025

[![Notebook check](../../actions/workflows/main.yml/badge.svg)](../../actions/workflows/main.yml)

## Author

👩🏽‍💻 Anjana Niranjanan | ESPM 157 | Fall 2026 | UC Berkeley

## Description

In October 2020, my family and I were placed under mandatory evacuation due to wildfires near my hometown of Lake Forest, California. This experience was one of the biggest reasons I wanted to further explore the environmental impacts of wildfires beyond the immediate destruction they cause.

This project examines wildfire activity and fine particulate matter (PM2.5) concentrations across five Southern California counties: Los Angeles, Orange, Riverside, San Bernardino, and San Diego.

## Research Question

How has wildfire activity in Southern California changed between 2015 and 2025, and what is its relationship with regional air quality?

## Project Website & Interactive Dashboard

- Project Website: [Research Website — Beyond the Flames](https://anjananir1.github.io/final-project-anjana-niranjanan/)
- Interactive Dashboard: [Interactive Wildfire and Air Quality Dashboard](https://anjananir1.github.io/final-project-anjana-niranjanan/dashboard.html)

The research website presents my methodology, key findings, personal photographs, and conclusions. The interactive dashboard allows users to explore wildfire activity and PM2.5 concentrations, filter by year, compare different years, and download the data.
## Methodology

Using historical wildfire perimeters, county boundaries, and daily PM2.5 measurements, I examine both the geographic and temporal patterns of wildfire activity and air quality.

The analysis incorporates:

- Geospatial analysis and spatial intersections using GeoPandas.
- Annual wildfire perimeter counts and acreage calculations.
- County-level and regional PM2.5 averages.
- Pearson correlation analysis.
- Data visualizations using Plotnine.
- A localized case study of Orange County surrounding October 26, 2020.

## Key Findings

- In 2020, approximately 320,931 acres fell within recorded wildfire perimeters, the highest annual total during the study period.
- Although 2017 had more recorded wildfire perimeters, nearly 4.7 times as much land fell within recorded perimeters in 2020.
- Regional annual PM2.5 concentrations were highest in 2020, reaching approximately 12.34 µg/m³.
- Wildfire perimeter counts and acreage burned showed positive correlations with annual PM2.5 concentrations, with correlation coefficients of 0.689 and 0.563, respectively.
- In Orange County, average PM2.5 concentrations increased from 11.89 to 21.39 µg/m³, an increase of approximately 80%, when comparing the two weeks before October 26, 2020, with the two weeks beginning on that date.

Although these findings suggest a relationship between wildfire activity and air quality, other environmental factors may have influenced PM2.5 concentrations, and these correlations do not establish causation.

## Data Sources

- [CAL FIRE Historical California Fire Perimeters](https://services.arcgis.com/V6ZHFr6zdgNZuVG0/ArcGIS/rest/services/California_Fire_Perimeters/FeatureServer/0)
- [EPA AirData – Daily PM2.5 Measurements](https://aqs.epa.gov/aqsweb/airdata/download_files.html)
- [U.S. Census Bureau – 2024 Cartographic Boundary Files](https://www.census.gov/geographies/mapping-files/time-series/geo/cartographic-boundary.html)

## Project Files

- [Research Proposal](proposal.md)
- [Analysis Notebook](notebook.ipynb)
- [Python Dependencies](requirements.txt)
- [AI Usage Disclosure](DISCLOSURE.md)
- [Project Rubric](rubric.md)

## Setup

Install the dependencies listed in `requirements.txt`:

```bash
pip install -r requirements.txt
```

Open `notebook.ipynb` in Jupyter and run the cells from top to bottom.

An internet connection is required to retrieve the original datasets. Some cells may take several minutes to execute due to the size of the wildfire and air quality datasets.

## Links

- [ESPM 157 Course Website](https://espm-157.carlboettiger.info/)

## AI Usage

I used ChatGPT throughout this project to assist with some of the Python code, debugging, and notebook formatting. Some of the issues encountered during development included notebook formatting and some execution errors.

My personal experience with wildfires, selection of the study region, and decision to further examine Orange County in October 2020 informed the direction of this project. The numerical findings are based on the analysis of publicly available environmental datasets.

Additional information regarding AI usage is documented in [DISCLOSURE.md](DISCLOSURE.md).
