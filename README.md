# Deer-Vehicle-Collisions-in-GA
GIS analysis of deer-vehicle collisions in Georgia (2015-2022) using ArcGIS Pro to explore spatial patterns, collision hotspots, and temporal trends.

## OVERVIEW:
This project uses ArcGIS Pro to investigate the geographic distribution of deer-vehicle collisions throughout Georgia. Collision records were combined with road network data to identify areas with higher reported collision frequencies and examine annual and monthly patterns. 

## TOOLS & TECHNOLOGY:
- ArcGIS Pro
- Spatial Join
- XY Table To Point
- CSV Data Preparation
- Spatial & Temporal Analysis
- Data Visualization

## METHODOLOGY:
- Cleaned & filtered collision records to include Georgia.
- Converted Geographic coordinates into point features using XY Table to Point.
- Joined collision points to nearby road segments using a 50 U.S. foot search radius.
- Analyzed annual collision counts (2015-2021) and monthly collision percentages.

## KEY FINDINGS:
- Higher reported collision frequencies appeared along certain road segments in northern and central Georgia.
- 2020 had the highest annual collision count in the study period.
- October through December accounted for approximately 46.5% of reported collisions.
- November had the highest monthly percentage of 21.4%.

## DATA SOURCES:
- [Deer-Vehicle Collision Dataset - Cunningham (2022), Figshare](https://doi.org/10.6084/m9.figshare.21112903)
- [U.S. Census Bureau - TIGER/Line Shapefiles](https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.html)
- [U.S. Census Bureau - Georgia Road Network (2025)](https://catalog.data.gov/dataset/tiger-line-shapefile-2025-state-georgia-primary-and-secondary-roads)

Additional background research: [Stickles et al. (2015), Using Deer-Vehicle Collisions to Map White-tailed Deer Breeding Activity in Georgia.]( https://seafwa.org/journal/2015/using-deer-vehicle-collisions-map-white-tailed-deer-breeding-activity-georgia)

## LIMITATIONS:
Collision counts were not adjusted for road length, traffic volume, or vehicle miles traveled. Therefore, higher collision frequencies do not necessarily indicate higher collision risk.

## DOWNLOADS:
- [Download ArcGIS Pro Project Package (.ppkx)](https://github.com/brooklynhouse41/Deer-Vehicle-Collisions-in-GA/releases/tag/v1.0)
- [View Project Report (PDF)](report/Deer%20Vehicle%20Collisions%20in%20Georgia%20Report.pdf)

---

*Academic project completed for GIS 5510 at Jacksonville State University.*
