# gis-portland-floodplain-distressed-sales
ArcGIS Pro geospatial analysis mapping distressed property sales against FEMA 100- and 500-year floodplains in Portland, OR. Visualizes a 108% higher foreclosure rate in high-risk flood zones. 

# Distressed Property Sales in Portland’s FEMA Floodplains

## Project Overview
A city-wide geospatial assessment identifying spatial patterns between distressed property sales and flood zones in Portland, Oregon. By mapping CoreLogic MLS foreclosure and short sale data against FEMA 500- and 100-year floodplains, this project visualizes the disproportionate clustering of distressed sales in high flood-risk areas.

## Key Findings
The geospatial analysis revealed a distinct pattern of foreclosures consistently clustering in floodplain-intersecting neighborhoods, while short sales showed an inverse trend:
- **Higher Foreclosure Rates:** Total foreclosures were **108% higher** in neighborhoods intersecting a floodplain compared to non-floodplain neighborhoods.
- **Concentration of Risk:** ~68% of all foreclosures in the randomized comparison set occurred within neighborhoods containing a floodplain.
- **Divergent Trends:** Short sales were 13% lower in FEMA-designated floodplain neighborhoods.
- **Risk Ratio:** Floodplain neighborhoods demonstrated a foreclosure-to-short-sale ratio of **6.27**, compared to 2.62 in non-floodplain areas.

## GIS Methodology
*Note: Statistical randomization and data harmonization were performed in Stata; code to be added in a future update.*

1. **Data Integration & Spatial Joins:** Integrated base layers (FEMA floodplains), RLIS Neighborhood Boundaries, and CoreLogic property points (1998–2024). Executed spatial joins to aggregate point-level data to the neighborhood polygon level.
2. **Geoprocessing:** Utilized Buffer, Dissolve, and Project tools to prepare spatial layers and mitigate edge-case overlaps.
3. **Cartographic Design:** Clipped boundary layers to Portland city limits to eliminate regional visual noise and applied paired color symbology to distinguish treatment-control neighborhood groups against FEMA flood zones.

## Map Visualization
[View Project Image](https://github.com/derricksv/gis-portland-floodplain-distressed-sales/blob/main/distressed-properties-floodplain.png)

## Data Sources & Citations
- **Property Data:** CoreLogic MLS Residential Property Data (1998–2024)
- **Flood Zones:** FEMA National Flood Hazard Layer (NFHL)
- **Boundaries:** City of Portland Neighborhoods, Regional Land Information System (RLIS/Metro)
- **Projected Coordinate System:** NAD 1983 HARN StatePlane Oregon North FIPS 3601 Feet (WKID: 2913)

**Cartography & Analysis:** Derrick Santillan Valdez | 2026
