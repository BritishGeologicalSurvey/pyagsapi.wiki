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




