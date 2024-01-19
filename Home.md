PULS (PunktUdLedningsSystem - Point Source Discharge System) is the waste water authorities' database for master data and discharge data from point sources such as waste water treatment plants, industry, outfalls, and aquaculture facilities. PULS also collects municipal data on bathing water. The authorities can, via the user interface, report and make calculations on compliance with conditions and substance quantity discharge.

The information is retrieved from Denmark's public authorities in cooperation with private laboratories, who collect the original data via a REST service, and it is distributed both via the same REST service, a public web site, a distribution database, and via a wfs/wms endpoint. 

The REST API has predictable resource-oriented URLs, accepts form-encoded request bodies, returns JSON-encoded responses, and uses standard HTTP response codes, authentication, and verbs.

You can learn more about using the REST service via Swagger or collecting data via other endpoints via the links listed below.


| Environment | Type | Endpoint | 
| ----------- | ---------------- |----| 
| UDV | REST | ?|
| UDV | Swagger | ? |
| UDV | PULS Web Site | https://puls.udv.miljoeportal.dk/ |
| UDV | Geoserver WMS | ? |
| UDV | Geoserver WFS | ? |
| TEST | REST | ?|
| TEST | Swagger | ? |
| TEST | PULS Web Site | https://puls.test.miljoeportal.dk/ |
| TEST | Geoserver WMS | ? |
| TEST | Geoserver WFS | ? |
| DEMO | REST | ?|
| DEMO | Swagger | ? |
| DEMO | PULS Web Site | https://puls.demo.miljoeportal.dk/ |
| DEMO | Geoserver WMS | ? |
| DEMO | Geoserver WFS | ? |
| PROD | REST | ?|
| PROD | Swagger | ? |
| PROD | PULS Web Site | https://puls.miljoeportal.dk/ |
| PROD | Geoserver WMS | ? |
| PROD | Geoserver WFS | ? |

If you need information on how to use Swagger, we have added a small guideline [here](https://github.com/danmarksmiljoeportal/DkJord/wiki/Swagger---How-To).

If you need information on how to get authorized for using the REST endpoint, please click [here](https://github.com/danmarksmiljoeportal/DkJord/wiki/Authentication-and-Authorisation).

If you need help to get started using the REST API you can download the sample app from [here](https://github.com/danmarksmiljoeportal/DkJord/wiki/Sample-App).