# Urban heat around LA28 Olympic facilities

<img width="680" height="1348" alt="LA28VenuePlanMobile" src="https://github.com/user-attachments/assets/51377e23-9195-4a3f-82aa-6f7af7775119" />

## About: 
As the LA28 Olympic Games approaches, many events will take place within stadiums and parks outside and the main concern will be the intense heat that comes with the summer. As a result the LA28 community will be taking action by providing more shade and heat mitigation for the athletes, spectators, and workers. The goal of this notebook is to calculate the average surface temperature in a 500 meter radius of each LA28 Olympic facility and analyze which facilities sit in areas hotter or cooler than the Los Angeles. We will use Landsat Collection 2 Level-2 data for surface temperature at a specific summer day with clear skies. After visualizing which facilities will be cooler or hotter than the average urban area temperature, we can identify the facilities that need to be prioritized for heat mitigation. 

## Repository Structure:

This repository contains a data folder that holds the LA28 facility csv file that contains the names of the facility and the coordinates. It also contains the urban area polygon dataset that has all the urban area boundaries across the United States. However we have a gitignore file to prevent the large dataset from bloating the repository. The main code and graphs are within the Jupyter notebook olympic-urban-heat.ipynb. Finally the README.md file is a summary of what is contained inside the repository and what it accomplishes. 

```text
|   .gitignore
|   olympic-urban-heat.ipynb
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
The data is housed in the data folder called 'data' and in order to run the notebook, you will need to download all the data files. To access the Landsat data, follow the code to be able to obtain the surface temperature raster data.


## Citations:
* Microsoft. (n.d.). Landsat Collection 2 Level-2 [Data set]. Microsoft Planetary Computer. https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2
* U.S. Census Bureau. (2026). 2026 TIGER/Line shapefiles [Data set]. https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.2026.html
* Galaz Garcia, C. (n.d.). LA28-facilities [Data set]. Google Drive. https://drive.google.com/drive/folders/1USqhiMLyN8GE05B8WJmHabviJGnmAsLP
* LA28, “Venues,” LA28. 2026. Available: https://la28.org/en/games-plan/venues.html. [Accessed: Nov. 24, 2026]
* Wikipedia contributors, “Venues of the 2028 Summer Olympics and Paralympics,” Wikipedia. 2026. Available: https://en.wikipedia.org/wiki/Venues_of_the_2028_Summer_Olympics_and_Paralympics. [Accessed: Nov. 24, 2026]
