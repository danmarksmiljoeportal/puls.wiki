# Layers: 
PULS offers distribution tables that extract data from the main database and expose these in a simplified model to data consumers. These data consumers are e.g. geoserver (exposing the data as wfs/wms). Below, we will explain each layer offered by the Geoserver.


|Name| Description| WMS | WFS |
|--|--|--|--|
| Regnbetingede Udløb: Stamdata |  Indeholder data om regnbetingede udløb, som de er indberettet til PULS (PunktUdLedningsSystem) som samler vandmålinger fra punktkilder såsom industri, regnbetingede udløb og spredt bebyggelse samt badevand. Myndigheder kan via PULS indberette spildevands- og badevandsdata og foretage beregninger. Datasættene indeholder stamdataoplysninger som fx som fx navn på RBU, lokalitet, ejer, myndighed, rensetype, og bygværkstype. | [Example](https://pulsgeo.miljoeportal.dk/geoserver/wms?layers=puls%3aRegnbetingedeudloeb&SERVICE=WMS&VERSION=1.3.0&REQUEST=GetMap&FORMAT=image%2Fpng&TRANSPARENT=TRUE&WIDTH=256&HEIGHT=256&CRS=EPSG%3A25832&STYLES=&BBOX=450000%2C6280000%2C560000%2C6390000) | [Example](https://pulsgeo.miljoeportal.dk/geoserver/wfs?REQUEST=GetFeature&SERVICE=WFS&VERSION=1.0.0&Typename=puls:Regnbetingedeudloeb&BBOX=257261.69844020798,5904506.065857885,862738.301559792,6495493.934142115&maxFeatures=5)
| Akvakulturanlæg: Stamdata | Indeholder data om akvakulturanlæg, som de er indberettet til PULS (PunktUdLedningsSystem) som samler vandmålinger fra punktkilder såsom industri, regnbetingede udløb og spredt bebyggelse samt badevand. Datasættene indeholder stamdataoplysninger som fx navn på anlæg, lokalitet, ejer, myndighed, udledningspunkt, type og rensetype. | [Example](https://pulsgeo.miljoeportal.dk/geoserver/wms?REQUEST=GetMap&SERVICE=WMS&VERSION=1.3.0&FORMAT=image%2Fpng&STYLES=&TRANSPARENT=TRUE&LAYERS=puls%3AAkvakulturanlaeg&WIDTH=673&HEIGHT=779&CRS=EPSG%3A25832&BBOX=484092.9818218718%2C6151105.993615708%2C555320.3387614393%2C6233594.973206532) | [Example](https://pulsgeo.miljoeportal.dk/geoserver/wfs?REQUEST=GetFeature&SERVICE=WFS&VERSION=1.0.0&Typename=puls:Akvakulturanlaeg&BBOX=257261.69844020798,5904506.065857885,862738.301559792,6495493.934142115&maxFeatures=5)
| Badevand: Stamdata | Indeholder data om badevandsstationer, som de er indberettet til PULS (PunktUdLedningsSystem) som samler vandmålinger fra punktkilder såsom industri, regnbetingede udløb og spredt bebyggelse samt badevand. Myndigheder kan via PULS indberette spildevands- og badevandsdata og foretage beregninger. Her kontrollerer kommuner løbende badevandskvaliteten fra 1. juni til 1. september. Datasættet indeholder stamdataoplysninger, herunder stationstype, vandtype, vandområde mv. | [Example](https://pulsgeo.miljoeportal.dk/geoserver/wms?REQUEST=GetMap&SERVICE=WMS&VERSION=1.3.0&FORMAT=image%2Fpng&STYLES=&TRANSPARENT=TRUE&LAYERS=puls%3ABadevand&WIDTH=673&HEIGHT=779&CRS=EPSG%3A25832&BBOX=484092.9818218718%2C6151105.993615708%2C555320.3387614393%2C6233594.973206532) |  [Example](https://pulsgeo.miljoeportal.dk/geoserver/wfs?REQUEST=GetFeature&SERVICE=WFS&VERSION=1.0.0&Typename=puls:Badevand&BBOX=257261.69844020798,5904506.065857885,862738.301559792,6495493.934142115&maxFeatures=5)|
| Kontrolstation: Stamdata | Indeholder data om badevandsstationer, som de er indberettet til PULS (PunktUdLedningsSystem) som samler vandmålinger fra punktkilder såsom industri, regnbetingede udløb og spredt bebyggelse samt badevand. Myndigheder kan via PULS indberette spildevands- og badevandsdata og foretage beregninger. Kontrolstationer er et supplement til badevandsstationer ift måling af badevand. | [Example](https://pulsgeo.miljoeportal.dk/geoserver/wms?REQUEST=GetMap&SERVICE=WMS&VERSION=1.3.0&FORMAT=image%2fpng&STYLES=Control&LAYERS=puls:Kontrol&WIDTH=1905&HEIGHT=865&CRS=EPSG:25832&BBOX=450738.782646061%2c6142586.472112401%2c471008.10051735415%2c6151790.125634012) | [Example](https://pulsgeo.miljoeportal.dk/geoserver/ows?SERVICE=WFS&VERSION=1.0.0&REQUEST=GetFeature&typeNames=puls:Kontrol&&maxFeatures=5) |
| Renseanlæg: Udløb | Indeholder data om renseanlæg og deres udløb | [Example](https://pulsgeo.miljoeportal.dk/geoserver/wms?REQUEST=GetMap&SERVICE=WMS&VERSION=1.3.0&FORMAT=image%2Fpng&STYLES=&TRANSPARENT=TRUE&LAYERS=puls%3ARenseanlaegudloeb&WIDTH=673&HEIGHT=779&CRS=EPSG%3A25832&BBOX=484092.9818218718%2C6151105.993615708%2C555320.3387614393%2C6233594.973206532) | [Example](https://pulsgeo.miljoeportal.dk/geoserver/wfs?REQUEST=GetFeature&SERVICE=WFS&VERSION=1.0.0&Typename=puls:Renseanlaegudloeb&BBOX=257261.69844020798,5904506.065857885,862738.301559792,6495493.934142115&maxFeatures=5)|

# **Regnbetingede Udløb: Stamdata**
 ## Attributes
| Name | Type | Required | Values |
|--|--|--|--|
| OutfallId | string | Ja |  |
| Position | Point | Ja |  |
| Name | string | Ja |  |
| ReducedArea | double | Nej |  |
| RetentionBasinVolume | double | Ja |  |
| Type | string | Ja |  |
| SewerStructure | string | Nej | 0: ikke oplyst<br>1: SE<br>2: SF<br>3: OV<br>4: OVI<br>5: OS<br>6: OSI<br>7: OF<br>8: OFI<br>9: OK<br>10: OKI<br>11: NL<br>12: BE<br>13: UR<br>14: Bypass<br>15: SE Plan<br>16: SF Plan<br>17: SKYBRUD |
| Authority | string | Nej |  |
| Owner | string | Nej |  |
| Started | dateTime | Ja |  |
| Closed | string | Nej |  |
| LatestDischargeYear | int | Nej |  |
| LatestDischargeVolume | int | Nej |  |
| LatestDischargeOverflows | int | Nej |  |
| LatestDischargeCod | int | Nej |  |
| LatestDischargeBod | int | Nej |  |
| LatestDischargeNitrogen | int | Nej |  |
| LatestDischargePhosphor | double | Nej |  |
| LatestNormalDischargeYear | int | Nej |  |
| LatestNormalDischargeVolume | int | Nej |  |
| LatestNormalDischargeOverflows | int | Nej |  |
| LatestNormalDischargeCod | int | Nej |  |
| LatestNormalDischargeBod | int | Nej |  |
| LatestNormalDischargeNitrogen | int | Nej |  |
| LatestNormalDischargePhosphor | double | Nej |  |
| MixingZone | double | Nej | Blandingszonens **diameter** i meter |
| MixingZoneArea | Polygon | Nej | Blandingszonen som polygon — cirkel om `Position` med radius `MixingZone`|

## Indications (Outfall types based on SewerStructure)
<img width="1097" height="705" alt="image" src="https://github.com/user-attachments/assets/4166208a-3555-4d15-8d2f-c24905aa4f34" />

- Seperat regnvand uden bassin: SewerStructure = 1 and the station is still active.
- Seperat regnvand uden bassin (nedlagt): SewerStructure = 1 and the station has been closed.
- Seperat regnvand med bassin: SewerStructure = 2 and the station is still active.
- Seperat regnvand med bassin (nedlagt): SewerStructure = 2 and the station has been closed.
- Overløbsbygværk uden bassin: SewerStructure IN (3, 4)  and the station is still active.
- Overløbsbygværk uden bassin (nedlagt): SewerStructure IN (3, 4)  and the station has been closed.
- Overløbsbygværk med bassin: SewerStructure IN (5, 6, 7, 8, 9, 10) and the station is still active.
- Overløbsbygværk med bassin (nedlagt): SewerStructure IN (5, 6, 7, 8, 9, 10) and the station has been closed.
- Andet: Others will be categorized in Andet and the station is still active.
- Andet (nedlagt): Others will be categorized in Andet and the station has been closed.
- Blandingszone: a blue unfilled circle is drawn around the outfall when `MixingZone` is set. It is only rendered when zoomed in closer than scale 1:11.427.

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
![Akvakulturanlag](https://github.com/user-attachments/assets/b604cedc-5bd8-4f5e-beb2-07e3a535155d)
- Aktive: The station is still active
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
| Closed | datetime | Nej |
| BathingPoint| boolean | Ja |
| WinterBathingPoint| boolean | Ja |
| HandicapAccess| boolean | Ja |

## Indications (based on their latest classification):
![image](https://github.com/user-attachments/assets/4ab96251-30ef-42c1-bc8a-fdd7324bd4bd)

- Udmærket: Excellent
- God: Good 
- Tilfredsstillende: Sufficient
- Ringe: Poor
- Utilgængelig: Unavailable
- Nedlagt: Closed down

# **Kontrolstation: Stamdata**
 ## Attributes
| Name | Type | Required |
|--|--|--|
| BathingwaterStationId | string | Ja |
| Position | Point | Ja |
| Name | string | Ja |
| EarlierDkbw | int | Nej |
| Responsible | string | Nej |
| StatementUrl | string | Nej |
| LatestClassification | string | Nej |
| LatestSample | string | Nej |
| ProfileUrl | string | Nej |
| WaterType | string | Ja |
| BlueFlag | boolean | Ja |
| Closed | datetime | Nej |
| BathingPoint| boolean | Ja |
| WinterBathingPoint| boolean | Ja |
| HandicapAccess| boolean | Ja |

## Indications (based on their activeness):
![image](https://github.com/user-attachments/assets/46f4c7ee-67bf-4dc9-ae03-97225221535b)
- Aktiv: The station is still active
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
![Renseanlag](https://github.com/user-attachments/assets/6bfe43bd-78f5-4e1b-9e55-950a0ed1fc7c)
- Aktiv: The station is still active
- Nedlagt: The station has been closed.


# Renseanlæg Udløb
## Attributes
| Name | Type | Required |
|--|--|--|
| WwtpId | string | Ja |
| WwtpName | string | Ja |
| WwtpPosition | Point | Ja |
| WwtpAuthority | string | Nej |
| WwtpDesignedCapacity | int | Ja |
| WwtpAuthorizedLoad | int | Nej |
| WwtpTreatmentType | string | Nej |
| WwtpAuthorizedLoadInterval | string | Nej |
| WwtpOwner | string | Nej |
| WwtpStarted | dateTime | Ja |
| WwtpClosed | string | Nej |
| WwtpDischargeType | string | Nej |
| WwtpLatestDischargeYear | int | Nej |
| WwtpLatestDischargeVolume | int | Nej |
| WwtpLatestDischargeCod | int | Nej |
| WwtpLatestDischargeBod | int | Nej |
| WwtpLatestDischargeNitrogen | int | Nej |
| WwtpLatestDischargePhosphor | double | Nej |
| OutletId | guid | Ja |
| Name | string | Ja |


## Indications:
<img width="866" height="147" alt="image" src="https://github.com/user-attachments/assets/949787a4-d861-4346-921d-3eebc69ef2a4" />
