PULS (PunktUdLedningsSystem - Point Source Discharge System) is the waste water authorities' database for master data and discharge data from point sources such as waste water treatment plants, industry, outfalls, and aquaculture facilities. PULS also collects municipal data on bathing water. The authorities can, via the user interface, report and make calculations on compliance with conditions and substance quantity discharge.

The information is retrieved from Denmark's public authorities in cooperation with private laboratories, who collect the original data via a REST service, and it is distributed both via the same REST service, a public web site, a distribution database, and via a wfs/wms endpoint. 

The REST API has predictable resource-oriented URLs, accepts form-encoded request bodies, returns JSON-encoded responses, and uses standard HTTP response codes, authentication, and verbs.

You can learn more about using the REST service via Swagger or collecting data via other endpoints via the links listed below.


|Environment| Type | Endpoint | Note|
|--|--|--|--|
| UDV | Rest | https://puls-api.udv.miljoeportal.dk |
| UDV | API Spec | https://puls-api.udv.miljoeportal.dk/openapi/ |
| UDV | PULS Web Site | https://puls.udv.miljoeportal.dk/ |
| UDV  | Geoserver WMS | https://pulsgeo.udv.miljoeportal.dk/geoserver/wms | [Example](https://pulsgeo.udv.miljoeportal.dk/geoserver/wms?REQUEST=GetMap&SERVICE=WMS&VERSION=1.3.0&FORMAT=image%2Fpng&STYLES=&TRANSPARENT=TRUE&LAYERS=puls%3ARegnbetingedeudloeb&WIDTH=1004&HEIGHT=865&CRS=EPSG%3A25832&BBOX=675344.0428901701%2C6146651.63970497%2C676477.989667552%2C6147628.595842854) 
| UDV  | Geoserver WFS | https://pulsgeo.udv.miljoeportal.dk/geoserver/wfs | [Example](https://pulsgeo.udv.miljoeportal.dk/geoserver/wfs?REQUEST=GetFeature&SERVICE=WFS&VERSION=1.0.0&Typename=puls%3ABadevand&maxFeatures=5)
| UDV | OWS | https://pulsgeo.udv.internal.miljoeportal.dk/geoserver/ows | For PULS's internal use only|
| TEST | Rest | https://puls-api.test.miljoeportal.dk |
| TEST | API Spec | https://puls-api.test.miljoeportal.dk/openapi/ |
| TEST | PULS Web Site | https://puls.test.miljoeportal.dk/ |
| TEST  | Geoserver WMS | https://pulsgeo.test.miljoeportal.dk/geoserver/wms | [Example](https://pulsgeo.test.miljoeportal.dk/geoserver/wms?REQUEST=GetMap&SERVICE=WMS&VERSION=1.3.0&FORMAT=image%2Fpng&STYLES=&TRANSPARENT=TRUE&LAYERS=puls%3ARegnbetingedeudloeb&WIDTH=1004&HEIGHT=865&CRS=EPSG%3A25832&BBOX=675344.0428901701%2C6146651.63970497%2C676477.989667552%2C6147628.595842854) 
| TEST  | Geoserver WFS | https://pulsgeo.test.miljoeportal.dk/geoserver/wfs |[Example](https://pulsgeo.test.miljoeportal.dk/geoserver/wfs?REQUEST=GetFeature&SERVICE=WFS&VERSION=1.0.0&Typename=puls%3ABadevand&maxFeatures=5)
| TEST | OWS | https://pulsgeo.test.internal.miljoeportal.dk/geoserver/ows | For PULS's internal use only|
| DEMO | Rest | https://puls-api.demo.miljoeportal.dk |
| DEMO | API Spec | https://puls-api.demo.miljoeportal.dk/openapi/ |
| DEMO | PULS Web Site | https://puls.demo.miljoeportal.dk/ |
| DEMO  | Geoserver WMS | https://pulsgeo.demo.miljoeportal.dk/geoserver/wms | [Example](https://pulsgeo.demo.miljoeportal.dk/geoserver/wms?REQUEST=GetMap&SERVICE=WMS&VERSION=1.3.0&FORMAT=image%2Fpng&STYLES=&TRANSPARENT=TRUE&LAYERS=puls%3ARegnbetingedeudloeb&WIDTH=1004&HEIGHT=865&CRS=EPSG%3A25832&BBOX=675344.0428901701%2C6146651.63970497%2C676477.989667552%2C6147628.595842854) 
| DEMO  | Geoserver WFS | https://pulsgeo.demo.miljoeportal.dk/geoserver/wfs |[Example](https://pulsgeo.demo.miljoeportal.dk/geoserver/wfs?REQUEST=GetFeature&SERVICE=WFS&VERSION=1.0.0&Typename=puls%3ABadevand&maxFeatures=5)
| DEMO | OWS | https://pulsgeo.demo.internal.miljoeportal.dk/geoserver/ows | For PULS's internal use only|
| PROD | Rest | https://puls-api.prod.miljoeportal.dk |
| PROD | API Spec | https://puls-api.prod.miljoeportal.dk/openapi/ |
| PROD | PULS Web Site | https://puls.miljoeportal.dk/ |
| PROD  | Geoserver WMS | https://pulsgeo.miljoeportal.dk/geoserver/wms | [Example](https://pulsgeo.miljoeportal.dk/geoserver/wms?REQUEST=GetMap&SERVICE=WMS&VERSION=1.3.0&FORMAT=image%2Fpng&STYLES=&TRANSPARENT=TRUE&LAYERS=puls%3ARegnbetingedeudloeb&WIDTH=1004&HEIGHT=865&CRS=EPSG%3A25832&BBOX=675344.0428901701%2C6146651.63970497%2C676477.989667552%2C6147628.595842854) 
| PROD  | Geoserver WFS | https://pulsgeo.miljoeportal.dk/geoserver/wfs | [Example](https://pulsgeo.miljoeportal.dk/geoserver/wfs?REQUEST=GetFeature&SERVICE=WFS&VERSION=1.0.0&Typename=puls%3ABadevand&maxFeatures=5)
| PROD | OWS | https://pulsgeo.internal.miljoeportal.dk/geoserver/ows | For PULS's internal use only|

If you need information on how to get authorized for using the REST endpoint, please click [here](https://github.com/danmarksmiljoeportal/puls/wiki/Authentication-and-Authorization).

If you need more information on the data of the wfs and wms endpoints, please click [here](https://github.com/danmarksmiljoeportal/puls/wiki/WFS-and-WMS).