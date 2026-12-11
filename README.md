# Urban heat around LA28 Olympic facilities

<img width="700" height="438" alt="images" src="https://github.com/user-attachments/assets/6b3cd3a7-3dbc-44a8-8d00-36bb26662c50" />

Architectural rendering of the proposed LA28 Olympic and Paralympic competition venues along the Long Beach waterfront. Image courtesy of LA28 (2025).

## About: 
As the LA28 Olympic Games approaches, many events will take place within stadiums and parks outside and the main concern will be the intense heat that comes with the summer. As a result the LA28 community will be taking action by providing more shade and heat mitigation for the athletes, spectators, and workers. The goal of this notebook is to calculate the average surface temperature in a 500 meter radius of each LA28 Olympic facility and analyze which facilities sit in areas hotter or cooler than the Los Angeles. We will use Landsat Collection 2 Level-2 data for surface temperature at a specific summer day with clear skies. After visualizing which facilities will be cooler or hotter than the average urban area temperature, we can identify the facilities that need to be prioritized for heat mitigation. 

## Repository Structure:

This repository contains a data folder that holds the LA28 facility csv file that contains the names of the facility and the coordinates. It also contains the urban area polygon dataset that has all the urban area boundaries across the United States. However we have a gitignore file to prevent the large dataset from bloating the repository. The main code and graphs are within the Jupyter notebook olympic-urban-heat.ipynb. Finally the README.md file is a summary of what is contained inside the repository and what it accomplishes. 

```text
|   .gitignore
|   olympic-urban-heat.ipynb
|   olympic-urban-heat.pdf
|   README.md
|   
\---data
    |   la28-facilities.csv
    \---tl_2026_us_uac20
            tl_2026_us_uac20.cpg
            tl_2026_us_uac20.dbf
            tl_2026_us_uac20.prj
            tl_2026_us_uac20.shp
            tl_2026_us_uac20.shp.ea.iso.xml
            tl_2026_us_uac20.shp.iso.xml
            tl_2026_us_uac20.shx
```

## Data:
The datasets required for this analysis are not included in the GitHub repository. To reproduce the analysis, create a directory named data in the root of the repository and download the following datasets.

### Landsat Collection 2 Level-2
The Landsat 8 surface temperature data are accessed remotely through the Microsoft Planetary Computer SpatioTemporal Asset Catalog (STAC). The notebook contains the necessary code to search for satellite scenes and retrieve the surface temperature band (lwir11). No manual download is required.

Data source: Microsoft Planetary Computer

### Los Angeles Urban Area
The urban area boundaries are obtained from the U.S. Census Bureau's 2026 TIGER/Line shapefiles. Download the national Urban Areas shapefile and extract its contents into the data/tl_2026_us_uac20/ directory.

Data source: 2026 TIGER/Line Shapefiles

Required shapefile: tl_2026_us_uac20.shp and its accompanying files.

### LA28 Facilities
The LA28 facilities dataset contains the names, geographic coordinates, and other characteristics of 19 permanent Olympic competition facilities. Download la28-facilities.csv from the Google Drive folder provided by the course instructor and place it directly in the data/ directory.

Data source: LA28 Facilities Dataset

## References:
* Galaz García, C. (n.d.-a). *EDS 220: Working with environmental datasets* [Course materials]. University of California, Santa Barbara. https://meds-eds-220.github.io/MEDS-eds-220-course/
* Galaz García, C. (n.d.-b). *LA28-facilities* [Data set]. Google Drive. https://drive.google.com/drive/folders/1USqhiMLyN8GE05B8WJmHabviJGnmAsLP
* LA28. (n.d.). *Venues*. https://la28.org/en/games-plan/venues.html
* Microsoft. (n.d.). *Landsat Collection 2 Level-2* [Data set]. Microsoft Planetary Computer. https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2
* U.S. Census Bureau. (2026). *2026 TIGER/Line shapefiles* [Data set]. https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.2026.html
* Venues of the 2028 Summer Olympics and Paralympics. (n.d.). In *Wikipedia*. Retrieved November 24, 2026, from https://en.wikipedia.org/wiki/Venues_of_the_2028_Summer_Olympics_and_Paralympics
