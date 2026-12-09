# Mapping Urban Heat Across LA28 Olympic Facilities
## EDS 220 Final Project Task 2

## About
This repository contains materials for task 2 of the final project for the course [EDS 220 - Working with Environmental Datasets](https://meds-eds-220.github.io/MEDS-eds-220-course/). This course is part of the [UCSB Masters in Environmental Data Science](https://bren.ucsb.edu/masters-programs/master-environmental-data-science). The purpose of this analysis is to analyze urban heat temperatures across LA28 Olympic facilities to identify potential priority zones for shade planning purposes. The analysis uses surface temperatures from Landsat data to compare average temperatures within a 500m buffer of each facility relative to the LA urban area.

## Repository Structure
```
la-heat-olympics
└── README.md
└── la-urban-heat-analysis.ipynb   # Main analysis
└── .gitignore
    └── data                       
        └── tl_2026_us_uac20/      # US Urban area shapefiles 
        └── la28-facilities.csv    # LA28 facility descriptions and locations
```

## Data Access
The surface temperature data come from the Landsat Collection 2 Level-2 dataset and are accessed through the [Microsoft Planetary Computer STAC catalog](https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2). The `lwir11` band is loaded in as a rioxarray raster. The LA urban area shapefile comes from the [Census Bureau’s 2026 TIGER/Line 'Urban Areas' shapefiles](https://www.census.gov/cgi-bin/geo/shapefiles/index.php) and filtered to Los Angeles. Finally, the facility dataset comes from the official LA28 venue list cross-referenced with the venue statuses on Wikipedia. The data contains all facilities in the urban LA area and the compiled dataset can be found in [this shared Google Drive](https://drive.google.com/drive/folders/1USqhiMLyN8GE05B8WJmHabviJGnmAsLP?usp=drive_link) under `la28-facilities.csv`.

## References
Earth Resources Observation and Science (EROS) Center. (2020). Landsat 8-9 Operational Land Imager / Thermal Infrared Sensor Level-2, Collection 2 [Data set]. U.S. Geological Survey. https://doi.org/10.5066/P9OGBGM6   

Galaz García, C. (n.d.). EDS 220 - working with environmental datasets. Github.Io. Retrieved December, 3, 2026, from https://meds-eds-220.github.io/MEDS-eds-220-course/  

LA28. (n.d.). 2028 Olympic & Paralympic competition venues. Retrieved November 24, 2026, from https://la28.org/en/games-plan/venues.html  

Microsoft Open Source, Matt McFarland, Rob Emanuele, Dan Morris, & Tom Augspurger (2022). microsoft/PlanetaryComputer: October 2022 (Version 2022.10.28) [Computer software]. Zenodo. https://doi.org/10.5281/zenodo.7261897  

U.S. Census Bureau. (2026). TIGER/Line Shapefiles: tl_2026_us_uac20 (2020 Census Urban Areas) [Data set]. U.S. Department of Commerce. https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.html    

Venues of the 2028 Summer Olympics and Paralympics. (2026, November 1). In Wikipedia. Retrieved November 24, 2026, from https://en.wikipedia.org/wiki/Venues_of_the_2028_Summer_Olympics_and_Paralympics
