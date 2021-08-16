# Infrastructure / Frameworks 

- Docker
- Kubernetes

# Standards

Shall conform with OGCAPI-Processes

* OGC API - Processes - Part 1: Core [examples using ReDoc](https://opengeospatial.github.io/architecture-dwg/api-processes/index.html)
* OGC API - Processes - Part 1: Core [draft on SwaggerHub](https://app.swaggerhub.com/apis/geoprocessing/WPS-all-in-one/1.0-draft.6-SNAPSHOT)
* OGC API - Processes - Part 1: Core [draft documentation](http://docs.ogc.org/DRAFTS/18-062.html) 
* OGC API - Processes - Part 1: Core [GitHub](https://github.com/opengeospatial/ogcapi-processes)

# Implementation Options

1. Use [pygeoapi](https://pygeoapi.io/)
  - Docs - https://docs.pygeoapi.io/en/latest/data-publishing/ogcapi-processes.html 
  - OGCAPI Processing Plugins - https://docs.pygeoapi.io/en/latest/plugins.html#processing-plugins 
2. Customized FastAPI Docker Image https://hub.docker.com/r/tiangolo/uvicorn-gunicorn-fastapi
  - Make conform with OGCAPI-Processes

# Requirements

Offer all functionality of https://gitlab.com/ags-data-format-wg/ags-python-library CLI

Match 
* Desktop - https://gitlab.com/ags-data-format-wg/ags-checker-desktop-app 
* Excel Add In - https://gitlab.com/RogerChandler/ags-validator-excel-add-in functionality

![AGS Desktop](https://github.com/BritishGeologicalSurvey/AGS-Validator/blob/main/agsdesktop.JPG?raw=true)

Upload AGS file / batch of files
Validate those files with print out of validation
Conversion of AGS to xlsx and xlsx to AGS

GUI Able to be reskinned simply - COPY .html & .css in the dockerfile 

### BGS Rules

They’ve highlighted a few rules they’d like to see in the AGS Validator/The AGS standard if not already (they’ve not had chance to look at the code yet), mainly as they’re required for our data centre use case and they’d like to see the official AGS validator integrated as part of our own workflows. 
 
1.	basic formatting: number of columns must match number of column headers
2.	groups must include PROJ, LOCA or HOLE, ABBR, TYPE, UNITS (and GEOL for BGS)
3.	FILE is required if the AGS file is submitted with other supporting non-AGS files
4.	DICT is required if any user defined groups or headings are present, otherwise only standard/default settings are used
1.	BGS system populates DICT with standard/default terms if no user defined groups are present. 
5.	LOCA/HOLE file must contain a minimum of 75 per cent valid coordinates
1.	If it doesn’t, doesn’t mean we won’t take it, but we would want to check with the submitter why it doesn’t
6.	the spatial referencing sytem or projection format should be specified in LOCA_GREF, LOCA_LREF or LOCA_LLZ columns (or HOLE equivalent)
7.	OSGB coordinates should be in the LOCA_NATE and LOCA_NATN columns(or HOLE equivalent)
8.	local grid reference coordinates should be in the LOCA_LOCX and LOCA_LOCY columns(or HOLE equivalent)
9.	LAT/LON coordinates should be in the LOCA_LAT and LOCA_LON columns(or HOLE equivalent)
10.	local coordinates should not be duplicated in the OSGB columns as this would indicate they have not been converted
1.	If this case the BGS ingestion removes the co-ords from the OSGB columns and assumes local grid 
2.	If OSGB and local cords are different they are assumed correct….
3.	LOCA_NATE/N sometimes contain Irish Grid co-ords which is correct, but it will fail stage2 validation (inside UK+NI Boundary check)
1.	In stage 2 validation these are copied to new columns and the OSGB co-ords are regenerated and inserted where possible (SW Ireland isn’t covered otherwise Lat/Long generated)  
11.	Check inside GB/Ireland coastline
12.	Check Test & Borehole ID’s match


* Format - Correct formatting containing no comma or quote errors, which may prevent the file from being processed automatically.
* Coordinates - Coordinates should be provided for all boreholes in British National Grid.
* Key fields - All key fields must appear in each group but may contain null data. Key fields are necessary to uniquely define the data.
* No orphan records - All records should relate to a parent sample or hole.
* No duplicate records - No duplicate records should be present as this breaks unique identifier rules.
* Complete information - Important but not mandatory fields should be populated, such as PROJ_CONT or PROJ_ID.
* Translated codes - All codes used should be present in ABBR.
* Numerical values - Although text can be stored in all AGS fields, this is not always appropriate for values relating to units, so these should contain numbers with remarks in a remarks field, if required.
* Lithostratigraphy Codes - Lithostratigraphy should be recorded as a BGS Lexicon code in GEOL_BGS. It should not just be recorded as part of the GEOL_DESC text.
* Null means null - Where there is no value the field should be null; it should not be padded out with zeros as this may affect statistical analysis.


