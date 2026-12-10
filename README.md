# Using false color imagery to visualize Palisades and Eaton

## About: 
The goal of this notebook is use the satellite imagery to visualize the regions that were affected by the Palisades and Eaton fire using both true color and false color imagery. Using the perimeter geospatial datasets we can use create a boundary around the perimeter of the affected regionst to confirm.

<img width="517" height="386" alt="images" src="https://github.com/user-attachments/assets/4d621ae9-7d96-4fd5-8253-4a7c2230f7d7" />

An aerial photograph of the Eaton Fire burning along the slopes of Mount Wilson on January 8, 2025. Image credit: Matt Muller, USDA Forest Service (2025).

## Repository Structure:

This repository contains a data folder that holds geopackage files of both perimeters of the Palisades and Eaton fires. It also houses the Landsat 8 satellite data needed to use color imagery to visualize the fire burn scars and EJI 2024 data for the census tract of California. However we have a gitignore file to prevent the large dataset from bloating the repository. The main code and graphs are within the Jupyter notebook hwk4-task2-false-color-Wang.ipynb. Finally the README.md file is a summary of what is contained inside the repository and what it accomplishes. 

```text
|   .gitignore
|   LA-fire-blog.ipynb
|   LA-fire-blog.pdf
|   README.md
|   
\---data
│   Eaton_Perimeter_20250121.geojson
│   landsat8-2025-02-23-palisades-eaton.nc
│   Palisades_Perimieter_20250121.geojson
│   
└───EJI_2024_California
    │   EJI_DATADICTIONARY_2024.csv
    │   EJI_DATADICTIONARY_2024.xlsx
    │   
    └───EJI_2024_California.gdb
            a00000001.gdbindexes
            a00000001.gdbtable
            a00000001.gdbtablx
            a00000001.TablesByName.atx
            a00000002.gdbtable
            a00000002.gdbtablx
            a00000003.gdbindexes
            a00000003.gdbtable
            a00000003.gdbtablx
            a00000004.CatItemsByPhysicalName.atx
            a00000004.CatItemsByType.atx
            a00000004.FDO_UUID.atx
            a00000004.gdbindexes
            a00000004.gdbtable
            a00000004.gdbtablx
            a00000004.horizon
            a00000004.spx
            a00000005.CatItemTypesByName.atx
            a00000005.CatItemTypesByParentTypeID.atx
            a00000005.CatItemTypesByUUID.atx
            a00000005.gdbindexes
            a00000005.gdbtable
            a00000005.gdbtablx
            a00000006.CatRelsByDestinationID.atx
            a00000006.CatRelsByOriginID.atx
            a00000006.CatRelsByType.atx
            a00000006.FDO_UUID.atx
            a00000006.gdbindexes
            a00000006.gdbtable
            a00000006.gdbtablx
            a00000007.CatRelTypesByBackwardLabel.atx
            a00000007.CatRelTypesByDestItemTypeID.atx
            a00000007.CatRelTypesByForwardLabel.atx
            a00000007.CatRelTypesByName.atx
            a00000007.CatRelTypesByOriginItemTypeID.atx
            a00000007.CatRelTypesByUUID.atx
            a00000007.gdbindexes
            a00000007.gdbtable
            a00000007.gdbtablx
            a00000009.gdbindexes
            a00000009.gdbtable
            a00000009.gdbtablx
            a00000009.horizon
            a00000009.spx
            gdb
            timestamps
```

## Data:
The data is housed in the data folder called 'data' and in order to run the notebook, you will need to download all the data files. 
* Landsat: This dataset contains Landsat 8 Collection 2 Level 2 surface reflectance data that is composed of a collection of spectral bands including red, blue, green bands and various infrared wavelengths to map out the surface of the Earth specifically in the LA region. Using these bands, allows us to create true and false color images.
* Eaton Perimeter: This dataset provides geospatial data of the fires of Eaton Canyon. It shows the region of California that was affected by the fire.
* Palisades Perimeter: This dataset provides geospatial data of the fires of the Palisades area. It shows the region of California that was affected by the fire.
* EJI: This dataset contains census tract-level data representing environmental burdens, social vulnerability, and health vulnerability across California. It also contains metadata dictionary of what each of the variables means.


## Citations:
* Microsoft planetary computer. (2024). Microsoft.Com. https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2
* Palisades and Eaton dissolved fire perimeters (2025). (2025). Arcgis.Com. https://egis-lacounty.hub.arcgis.com/maps/ad51845ea5fb4eb483bc2a7c38b2370c/about
* California Department of Forestry and Fire Protection. (2026a, August 6). Eaton fire. https://www.fire.ca.gov/incidents/2025/1/7/eaton-fire
* California Department of Forestry and Fire Protection. (2026b, April 9). Palisades fire. https://www.fire.ca.gov/incidents/2025/1/7/palisades-fire
* Agency for Toxic Substances and Disease Registry. (2024). 2024 Environmental Justice Index (EJI) [Data set]. Centers for Disease Control and Prevention. https://www.atsdr.cdc.gov/place-health/php/eji/index.html
