PULS (PunktUdLedningsSystem - Point Source Discharge System) is the waste water authorities' database for master data and discharge data from point sources such as waste water treatment plants, industry, outfalls, and aquaculture facilities. PULS also collects municipal data on bathing water. The authorities can, via the user interface, report and make calculations on compliance with conditions and substance quantity discharge.

The information is retrieved from Denmark's public authorities in cooperation with private laboratories, who collect the original data via a REST service, and it is distributed both via the same REST service, a public web site, a distribution database, and via a wfs/wms endpoint. 

The REST API has predictable resource-oriented URLs, accepts form-encoded request bodies, returns JSON-encoded responses, and uses standard HTTP response codes, authentication, and verbs.

You can learn more about using the REST service via Swagger or collecting data via other endpoints via the links listed below.


|Environment| Type | Endpoint | Note|
|--|--|--|--|
| UDV | Rest | https://puls-api.udv.miljoeportal.dk |
| UDV | API Spec | https://puls-api.udv.miljoeportal.dk/openapi/ |
| UDV | PULS Web Site | https://puls.udv.miljoeportal.dk/ |
| UDV  | Geoserver WMS | https://arld-udv-pulsgeo-app.azurewebsites.net/geoserver/wms | [Example](https://arld-udv-pulsgeo-app.azurewebsites.net/geoserver/wms?layers=puls%3aAkvakulturanlaeg&SERVICE=WMS&VERSION=1.3.0&REQUEST=GetMap&FORMAT=image%2Fpng&TRANSPARENT=TRUE&WIDTH=256&HEIGHT=256&CRS=EPSG%3A25832&STYLES=&BBOX=560000%2C6060000%2C780000%2C6280000) 
| UDV  | Geoserver WFS | https://arld-udv-pulsgeo-app.azurewebsites.net/geoserver/wfs | [Example](https://arld-udv-pulsgeo-app.azurewebsites.net/geoserver/wfs?REQUEST=GetFeature&SERVICE=WFS&VERSION=1.0.0&Typename=puls:Badevand&BBOX=257261.69844020798,5904506.065857885,862738.301559792,6495493.934142115&maxFeatures=5)
| UDV | OWS | https://puls-udv-geo-app.azurewebsites.net/geoserver/ows | For PULS's internal use only|
| TEST | Rest | https://puls-api.test.miljoeportal.dk |
| TEST | API Spec | https://puls-api.test.miljoeportal.dk/openapi/ |
| TEST | PULS Web Site | https://puls.test.miljoeportal.dk/ |
| TEST  | Geoserver WMS | https://arld-test-pulsgeo-app.azurewebsites.net/geoserver/wms | [Example](https://arld-test-pulsgeo-app.azurewebsites.net/geoserver/wms?layers=puls%3aAkvakulturanlaeg&SERVICE=WMS&VERSION=1.3.0&REQUEST=GetMap&FORMAT=image%2Fpng&TRANSPARENT=TRUE&WIDTH=256&HEIGHT=256&CRS=EPSG%3A25832&STYLES=&BBOX=560000%2C6060000%2C780000%2C6280000) 
| TEST  | Geoserver WFS | https://arld-test-pulsgeo-app.azurewebsites.net/geoserver/wfs |[Example](https://arld-test-pulsgeo-app.azurewebsites.net/geoserver/wfs?REQUEST=GetFeature&SERVICE=WFS&VERSION=1.0.0&Typename=puls:Badevand&BBOX=257261.69844020798,5904506.065857885,862738.301559792,6495493.934142115&maxFeatures=5)
| TEST | OWS | https://puls-test-geo-app.azurewebsites.net/geoserver/ows | For PULS's internal use only|
| DEMO | Rest | https://puls-api.demo.miljoeportal.dk |
| DEMO | API Spec | https://puls-api.demo.miljoeportal.dk/openapi/ |
| DEMO | PULS Web Site | https://puls.demo.miljoeportal.dk/ |
| DEMO  | Geoserver WMS | https://arld-demo-pulsgeo-app.azurewebsites.net/geoserver/wms | [Example](https://arld-demo-pulsgeo-app.azurewebsites.net/geoserver/wms?layers=puls%3aAkvakulturanlaeg&SERVICE=WMS&VERSION=1.3.0&REQUEST=GetMap&FORMAT=image%2Fpng&TRANSPARENT=TRUE&WIDTH=256&HEIGHT=256&CRS=EPSG%3A25832&STYLES=&BBOX=560000%2C6060000%2C780000%2C6280000) 
| DEMO  | Geoserver WFS | https://arld-demo-pulsgeo-app.azurewebsites.net/geoserver/wfs |[Example](https://arld-demo-pulsgeo-app.azurewebsites.net/geoserver/wfs?REQUEST=GetFeature&SERVICE=WFS&VERSION=1.0.0&Typename=puls:Badevand&BBOX=257261.69844020798,5904506.065857885,862738.301559792,6495493.934142115&maxFeatures=5)
| DEMO | OWS | https://puls-demo-geo-app.azurewebsites.net/geoserver/ows | For PULS's internal use only|
| PROD | Rest | https://puls-api.prod.miljoeportal.dk |
| PROD | API Spec | https://puls-api.prod.miljoeportal.dk/openapi/ |
| PROD | PULS Web Site | https://puls.miljoeportal.dk/ |
| PROD  | Geoserver WMS | https://arld-prod-pulsgeo-app.azurewebsites.net/geoserver/wms | [Example](https://arld-prod-pulsgeo-app.azurewebsites.net/geoserver/wms?layers=puls%3aAkvakulturanlaeg&SERVICE=WMS&VERSION=1.3.0&REQUEST=GetMap&FORMAT=image%2Fpng&TRANSPARENT=TRUE&WIDTH=256&HEIGHT=256&CRS=EPSG%3A25832&STYLES=&BBOX=560000%2C6060000%2C780000%2C6280000) 
| PROD  | Geoserver WFS | https://arld-prod-pulsgeo-app.azurewebsites.net/geoserver/wfs | [Example](https://arld-prod-pulsgeo-app.azurewebsites.net/geoserver/wfs?REQUEST=GetFeature&SERVICE=WFS&VERSION=1.0.0&Typename=puls:Badevand&BBOX=257261.69844020798,5904506.065857885,862738.301559792,6495493.934142115&maxFeatures=5)
| PROD | OWS | https://puls-prod-geo-app.azurewebsites.net/geoserver/ows | For PULS's internal use only|

If you need information on how to get authorized for using the REST endpoint, please click [here](https://github.com/danmarksmiljoeportal/DkJord/wiki/Authentication-and-Authorisation).

If you need more information on the data of the wfs and wms endpoints, please click [here](https://github.com/danmarksmiljoeportal/puls/wiki/WFS-and-WMS).