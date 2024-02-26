# Layers: 
PULS offers distribution tables that extract data from the main database and expose these in a simplified model to data consumers. These data consumers are e.g. geoserver (exposing the data as wfs/wms). Below, we will explain each layer offered by the Geoserver.


|Name| Description| WMS | WFS |
|--|--|--|--|
| Regnbetingede Udløb: Stamdata |  Indeholder data om regnbetingede udløb, som de er indberettet til PULS (PunktUdLedningsSystem) som samler vandmålinger fra punktkilder såsom industri, regnbetingede udløb og spredt bebyggelse samt badevand. Myndigheder kan via PULS indberette spildevands- og badevandsdata og foretage beregninger. Datasættene indeholder stamdataoplysninger som fx som fx navn på RBU, lokalitet, ejer, myndighed, rensetype, og bygværkstype. | [Example](https://arld-prod-pulsgeo-app.azurewebsites.net/geoserver/wms?layers=puls%3aRegnbetingedeudloeb&SERVICE=WMS&VERSION=1.3.0&REQUEST=GetMap&FORMAT=image%2Fpng&TRANSPARENT=TRUE&WIDTH=256&HEIGHT=256&CRS=EPSG%3A25832&STYLES=&BBOX=450000%2C6280000%2C560000%2C6390000) | [Example](https://arld-prod-pulsgeo-app.azurewebsites.net/geoserver/wfs?REQUEST=GetFeature&SERVICE=WFS&VERSION=1.0.0&Typename=puls:Regnbetingedeudloeb&BBOX=257261.69844020798,5904506.065857885,862738.301559792,6495493.934142115&maxFeatures=5)
| Akvakulturanlæg: Stamdata | Indeholder data om akvakulturanlæg, som de er indberettet til PULS (PunktUdLedningsSystem) som samler vandmålinger fra punktkilder såsom industri, regnbetingede udløb og spredt bebyggelse samt badevand. Datasættene indeholder stamdataoplysninger som fx navn på anlæg, lokalitet, ejer, myndighed, udledningspunkt, type og rensetype. | [Example](https://arld-prod-pulsgeo-app.azurewebsites.net/geoserver/wms?layers=puls%3aAkvakulturanlaeg&SERVICE=WMS&VERSION=1.3.0&REQUEST=GetMap&FORMAT=image%2Fpng&TRANSPARENT=TRUE&WIDTH=256&HEIGHT=256&CRS=EPSG%3A25832&STYLES=&BBOX=560000%2C5840000%2C780000%2C6060000) | [Example](https://arld-prod-pulsgeo-app.azurewebsites.net/geoserver/wfs?REQUEST=GetFeature&SERVICE=WFS&VERSION=1.0.0&Typename=puls:Akvakulturanlaeg&BBOX=257261.69844020798,5904506.065857885,862738.301559792,6495493.934142115&maxFeatures=5)
| Renseanlæg: Stamdata | Indeholder data om renseanlæg og virksomheder, som de er indberettet til PULS (PunktUdLedningsSystem) som samler vandmålinger fra punktkilder såsom industri, regnbetingede udløb og spredt bebyggelse samt badevand. Myndigheder kan via PULS indberette spildevands- og badevandsdata og foretage beregninger. Datasættene indeholder stamdataoplysninger som f.eks navn på renseanlæg, lokalitet, ejer, myndighed, udledningstype og rensetype. | [Example](https://arld-prod-pulsgeo-app.azurewebsites.net/geoserver/wms?layers=puls%3aRenseanlaeg&SERVICE=WMS&VERSION=1.3.0&REQUEST=GetMap&FORMAT=image%2Fpng&TRANSPARENT=TRUE&WIDTH=256&HEIGHT=256&CRS=EPSG%3A25832&STYLES=&BBOX=340000%2C5840000%2C560000%2C6060000) | [Example](https://arld-prod-pulsgeo-app.azurewebsites.net/geoserver/wfs?REQUEST=GetFeature&SERVICE=WFS&VERSION=1.0.0&Typename=puls:Renseanlaeg&BBOX=257261.69844020798,5904506.065857885,862738.301559792,6495493.934142115&maxFeatures=5)|
| Badevand: Stamdata | Indeholder data om badevandsstationer, som de er indberettet til PULS (PunktUdLedningsSystem) som samler vandmålinger fra punktkilder såsom industri, regnbetingede udløb og spredt bebyggelse samt badevand. Myndigheder kan via PULS indberette spildevands- og badevandsdata og foretage beregninger. Her kontrollerer kommuner løbende badevandskvaliteten fra 1. juni til 1. september. Datasættet indeholder stamdataoplysninger, herunder stationstype, vandtype, vandområde mv. | [Example](https://arld-prod-pulsgeo-app.azurewebsites.net/geoserver/wms?layers=puls%3aBadevand&SERVICE=WMS&VERSION=1.3.0&REQUEST=GetMap&FORMAT=image%2Fpng&TRANSPARENT=TRUE&WIDTH=256&HEIGHT=256&CRS=EPSG%3A25832&STYLES=&BBOX=560000%2C5840000%2C780000%2C6060000) |  [Example](https://arld-prod-pulsgeo-app.azurewebsites.net/geoserver/wfs?REQUEST=GetFeature&SERVICE=WFS&VERSION=1.0.0&Typename=puls:Badevand&BBOX=257261.69844020798,5904506.065857885,862738.301559792,6495493.934142115&maxFeatures=5)|


# **Regnbetingede Udløb: Stamdata**
 ## Attributes
| Name | Type | Required |
|--|--|--|
| OutfallId | string | Ja |
| Position | Point | Ja |
| Name | string | Ja |
| ReducedArea | double | Nej |
| RetentionBasinVolume | double | Ja |
| Type | string | Ja |
| SewerStructure | string | Nej |
| Authority | string | Nej |
| Owner | string | Nej |
| Started | dateTime | Ja |
| Closed | string | Nej |
| LatestDischargeYear | int | Nej |
| LatestDischargeVolume | int | Nej |
| LatestDischargeOverflows | int | Nej |
| LatestDischargeCod | int | Nej |
| LatestDischargeBod | int | Nej |
| LatestDischargeNitrogen | int | Nej |
| LatestDischargePhosphor | double | Nej |

## Indications (Outfall types based on SewerStructure):
![image](https://github.com/danmarksmiljoeportal/puls/assets/33823923/196e7392-3f2c-43a3-8f9d-aa4e539e40b3)
- Separat regnvand uden bassin: SewerStructure = 1
- Separat regnvand med bassin: SewerStructure = 2
- Overløbsbygværk uden bassin: SewerStructure IN (3, 4) 
- Overløbsbygværk med bassin: SewerStructure IN (5, 6, 7, 8, 9, 10)
- Others will be categorized in Andet.

# Akvakulturanlæg: Stamdata
## Attributes
| Name | Type | Required |
|--|--|--|
| AquaculturePlantId | string | Ja |
| Position | Point | Ja |
| Name | string | Ja |
| Type | string | Ja |
| Authority | string | Nej |
| Owner | string | Nej |
| Started | dateTime | Ja |
| Closed | string | Nej |
| LatestDischargeYear | int | Nej |
| LatestDischargeVolume | int | Nej |
| LatestDischargeBod | int | Nej |
| LatestDischargeNitrogen | int | Nej |
| LatestDischargePhosphor | double | Nej |
| LatestProductionYear | int | Nej |
| LatestProduction | double | Nej |

## Indications (based on their activeness):
![image](https://github.com/danmarksmiljoeportal/puls/assets/33823923/382db8ce-6b98-43be-80af-bfdb817512e7)
- Aktive: The station is still active
- Nedlagt: The station has been closed.

# Renseanlæg: Stamdata
## Attributes
| Name | Type | Required |
|--|--|--|
| WwtpId | string | Ja |
| Position | Point | Ja |
| Name | string | Ja |
| DesignedCapacity | int | Ja |
| AuthorizedLoad | int | Nej |
| TreatmentType | string | Nej |
| Authority | string | Nej |
| Owner | string | Nej |
| Started | dateTime | Ja |
| Closed | string | Nej |
| DischargeType | string | Nej |
| LatestDischargeYear | int | Nej |
| LatestDischargeVolume | int | Nej |
| LatestDischargeCod | int | Nej |
| LatestDischargeBod | int | Nej |
| LatestDischargeNitrogen | int | Nej |
| LatestDischargePhosphor | double | Nej |

## Indications (based on their activeness):
![image](https://github.com/danmarksmiljoeportal/puls/assets/33823923/39f2c34d-dfed-4f5b-9151-60e6550ebff1)
- Aktiv: The station is still active
- Nedlagt: The station has been closed.

# **Badevand: Stamdata**
 ## Attributes
| Name | Type | Required |
|--|--|--|
| BathingwaterStationId | string | Ja |
| Position | Point | Ja |
| Name | string | Ja |
| Dkbw | int | Ja |
| Responsible | string | Nej |
| StatementUrl | string | Nej |
| LatestClassification | string | Nej |
| LatestSample | string | Nej |
| ReportUrl | string | Ja |
| ProfileUrl | string | Nej |
| WaterType | string | Ja |
| BlueFlag | boolean | Ja |

## Indications (based on their latest classification):
![image](https://github.com/danmarksmiljoeportal/puls/assets/33823923/1db89e03-0fd9-488a-b7cd-1842778c7bb9)
- Udmærket: Excellent
- God: Good 
- Tilfredsstillende: Sufficient
- Ringe: Poor
- Utilgængelig: Unavailable