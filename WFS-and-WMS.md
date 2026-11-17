# Layers: 
PULS offers distribution tables that extract data from the main database and expose these in a simplified model to data consumers. These data consumers are e.g. geoserver (exposing the data as wfs/wms). Below, we will explain each layer offered by the Geoserver.

> **Active and closed (nedlagt) facilities are split into separate layers (release 26.3, CR 199868).**
> Five layers now hold only the active facilities, and each has a `<Name>nedlagt` twin that holds only the closed ones: Regnbetingede Udløb, Akvakulturanlæg, Badevand, Kontrolstation and Renseanlæg. A facility counts as closed as soon as its `Closed` date is set, also if that date is in the future. Each twin has exactly the same attributes as its active layer.
> Renseanlæg: Udløb is **not** split: it still holds every outlet.
> The `nedlagt` layers are available on an environment once release 26.3 is deployed there, so the `nedlagt` example links below answer only after that.

|Name| Description| WMS | WFS |
|--|--|--|--|
| Regnbetingede Udløb: Stamdata |  Indeholder data om regnbetingede udløb, som de er indberettet til PULS (PunktUdLedningsSystem) som samler vandmålinger fra punktkilder såsom industri, regnbetingede udløb og spredt bebyggelse samt badevand. Myndigheder kan via PULS indberette spildevands- og badevandsdata og foretage beregninger. Datasættene indeholder stamdataoplysninger som fx som fx navn på RBU, lokalitet, ejer, myndighed, rensetype, og bygværkstype. Laget indeholder kun aktive udløb. | [Example](https://pulsgeo.miljoeportal.dk/geoserver/wms?layers=puls%3aRegnbetingedeudloeb&SERVICE=WMS&VERSION=1.3.0&REQUEST=GetMap&FORMAT=image%2Fpng&TRANSPARENT=TRUE&WIDTH=256&HEIGHT=256&CRS=EPSG%3A25832&STYLES=&BBOX=450000%2C6280000%2C560000%2C6390000) | [Example](https://pulsgeo.miljoeportal.dk/geoserver/wfs?REQUEST=GetFeature&SERVICE=WFS&VERSION=1.0.0&Typename=puls:Regnbetingedeudloeb&BBOX=257261.69844020798,5904506.065857885,862738.301559792,6495493.934142115&maxFeatures=5)
| Regnbetingede Udløb: Stamdata (nedlagt) | Indeholder de nedlagte regnbetingede udløb. Samme attributter som Regnbetingede Udløb: Stamdata. | [Example](https://pulsgeo.miljoeportal.dk/geoserver/wms?layers=puls%3aRegnbetingedeudloebnedlagt&SERVICE=WMS&VERSION=1.3.0&REQUEST=GetMap&FORMAT=image%2Fpng&TRANSPARENT=TRUE&WIDTH=256&HEIGHT=256&CRS=EPSG%3A25832&STYLES=&BBOX=450000%2C6280000%2C560000%2C6390000) | [Example](https://pulsgeo.miljoeportal.dk/geoserver/wfs?REQUEST=GetFeature&SERVICE=WFS&VERSION=1.0.0&Typename=puls:Regnbetingedeudloebnedlagt&BBOX=257261.69844020798,5904506.065857885,862738.301559792,6495493.934142115&maxFeatures=5)
| Akvakulturanlæg: Stamdata | Indeholder data om akvakulturanlæg, som de er indberettet til PULS (PunktUdLedningsSystem) som samler vandmålinger fra punktkilder såsom industri, regnbetingede udløb og spredt bebyggelse samt badevand. Datasættene indeholder stamdataoplysninger som fx navn på anlæg, lokalitet, ejer, myndighed, udledningspunkt, type og rensetype. Laget indeholder kun aktive anlæg. | [Example](https://pulsgeo.miljoeportal.dk/geoserver/wms?REQUEST=GetMap&SERVICE=WMS&VERSION=1.3.0&FORMAT=image%2Fpng&STYLES=&TRANSPARENT=TRUE&LAYERS=puls%3AAkvakulturanlaeg&WIDTH=673&HEIGHT=779&CRS=EPSG%3A25832&BBOX=484092.9818218718%2C6151105.993615708%2C555320.3387614393%2C6233594.973206532) | [Example](https://pulsgeo.miljoeportal.dk/geoserver/wfs?REQUEST=GetFeature&SERVICE=WFS&VERSION=1.0.0&Typename=puls:Akvakulturanlaeg&BBOX=257261.69844020798,5904506.065857885,862738.301559792,6495493.934142115&maxFeatures=5)
| Akvakulturanlæg: Stamdata (nedlagt) | Indeholder de nedlagte akvakulturanlæg. Samme attributter som Akvakulturanlæg: Stamdata. | [Example](https://pulsgeo.miljoeportal.dk/geoserver/wms?REQUEST=GetMap&SERVICE=WMS&VERSION=1.3.0&FORMAT=image%2Fpng&STYLES=&TRANSPARENT=TRUE&LAYERS=puls%3AAkvakulturanlaegnedlagt&WIDTH=673&HEIGHT=779&CRS=EPSG%3A25832&BBOX=484092.9818218718%2C6151105.993615708%2C555320.3387614393%2C6233594.973206532) | [Example](https://pulsgeo.miljoeportal.dk/geoserver/wfs?REQUEST=GetFeature&SERVICE=WFS&VERSION=1.0.0&Typename=puls:Akvakulturanlaegnedlagt&BBOX=257261.69844020798,5904506.065857885,862738.301559792,6495493.934142115&maxFeatures=5)
| Badevand: Stamdata | Indeholder data om badevandsstationer, som de er indberettet til PULS (PunktUdLedningsSystem) som samler vandmålinger fra punktkilder såsom industri, regnbetingede udløb og spredt bebyggelse samt badevand. Myndigheder kan via PULS indberette spildevands- og badevandsdata og foretage beregninger. Her kontrollerer kommuner løbende badevandskvaliteten fra 1. juni til 1. september. Datasættet indeholder stamdataoplysninger, herunder stationstype, vandtype, vandområde mv. Laget indeholder kun aktive stationer. | [Example](https://pulsgeo.miljoeportal.dk/geoserver/wms?REQUEST=GetMap&SERVICE=WMS&VERSION=1.3.0&FORMAT=image%2Fpng&STYLES=&TRANSPARENT=TRUE&LAYERS=puls%3ABadevand&WIDTH=673&HEIGHT=779&CRS=EPSG%3A25832&BBOX=484092.9818218718%2C6151105.993615708%2C555320.3387614393%2C6233594.973206532) |  [Example](https://pulsgeo.miljoeportal.dk/geoserver/wfs?REQUEST=GetFeature&SERVICE=WFS&VERSION=1.0.0&Typename=puls:Badevand&BBOX=257261.69844020798,5904506.065857885,862738.301559792,6495493.934142115&maxFeatures=5)|
| Badevand: Stamdata (nedlagt) | Indeholder de nedlagte badevandsstationer. Samme attributter som Badevand: Stamdata. | [Example](https://pulsgeo.miljoeportal.dk/geoserver/wms?REQUEST=GetMap&SERVICE=WMS&VERSION=1.3.0&FORMAT=image%2Fpng&STYLES=&TRANSPARENT=TRUE&LAYERS=puls%3ABadevandnedlagt&WIDTH=673&HEIGHT=779&CRS=EPSG%3A25832&BBOX=484092.9818218718%2C6151105.993615708%2C555320.3387614393%2C6233594.973206532) |  [Example](https://pulsgeo.miljoeportal.dk/geoserver/wfs?REQUEST=GetFeature&SERVICE=WFS&VERSION=1.0.0&Typename=puls:Badevandnedlagt&BBOX=257261.69844020798,5904506.065857885,862738.301559792,6495493.934142115&maxFeatures=5)|
| Kontrolstation: Stamdata | Indeholder data om badevandsstationer, som de er indberettet til PULS (PunktUdLedningsSystem) som samler vandmålinger fra punktkilder såsom industri, regnbetingede udløb og spredt bebyggelse samt badevand. Myndigheder kan via PULS indberette spildevands- og badevandsdata og foretage beregninger. Kontrolstationer er et supplement til badevandsstationer ift måling af badevand. Laget indeholder kun aktive kontrolstationer. | [Example](https://pulsgeo.miljoeportal.dk/geoserver/wms?REQUEST=GetMap&SERVICE=WMS&VERSION=1.3.0&FORMAT=image%2fpng&STYLES=Control&LAYERS=puls:Kontrol&WIDTH=1905&HEIGHT=865&CRS=EPSG:25832&BBOX=450738.782646061%2c6142586.472112401%2c471008.10051735415%2c6151790.125634012) | [Example](https://pulsgeo.miljoeportal.dk/geoserver/ows?SERVICE=WFS&VERSION=1.0.0&REQUEST=GetFeature&typeNames=puls:Kontrol&&maxFeatures=5) |
| Kontrolstation: Stamdata (nedlagt) | Indeholder de nedlagte kontrolstationer. Samme attributter som Kontrolstation: Stamdata. | [Example](https://pulsgeo.miljoeportal.dk/geoserver/wms?REQUEST=GetMap&SERVICE=WMS&VERSION=1.3.0&FORMAT=image%2fpng&STYLES=ControlClosed&LAYERS=puls:Kontrolnedlagt&WIDTH=1905&HEIGHT=865&CRS=EPSG:25832&BBOX=450738.782646061%2c6142586.472112401%2c471008.10051735415%2c6151790.125634012) | [Example](https://pulsgeo.miljoeportal.dk/geoserver/ows?SERVICE=WFS&VERSION=1.0.0&REQUEST=GetFeature&typeNames=puls:Kontrolnedlagt&&maxFeatures=5) |
| Renseanlæg: Stamdata | Indeholder data om renseanlæg, som de er indberettet til PULS, fx navn, lokalitet, kapacitet, rensetype, ejer og myndighed. Laget indeholder kun aktive renseanlæg. | [Example](https://pulsgeo.miljoeportal.dk/geoserver/wms?REQUEST=GetMap&SERVICE=WMS&VERSION=1.3.0&FORMAT=image%2Fpng&STYLES=&TRANSPARENT=TRUE&LAYERS=puls%3ARenseanlaeg&WIDTH=673&HEIGHT=779&CRS=EPSG%3A25832&BBOX=484092.9818218718%2C6151105.993615708%2C555320.3387614393%2C6233594.973206532) | [Example](https://pulsgeo.miljoeportal.dk/geoserver/wfs?REQUEST=GetFeature&SERVICE=WFS&VERSION=1.0.0&Typename=puls:Renseanlaeg&BBOX=257261.69844020798,5904506.065857885,862738.301559792,6495493.934142115&maxFeatures=5)|
| Renseanlæg: Stamdata (nedlagt) | Indeholder de nedlagte renseanlæg. Samme attributter som Renseanlæg: Stamdata. | [Example](https://pulsgeo.miljoeportal.dk/geoserver/wms?REQUEST=GetMap&SERVICE=WMS&VERSION=1.3.0&FORMAT=image%2Fpng&STYLES=&TRANSPARENT=TRUE&LAYERS=puls%3ARenseanlaegnedlagt&WIDTH=673&HEIGHT=779&CRS=EPSG%3A25832&BBOX=484092.9818218718%2C6151105.993615708%2C555320.3387614393%2C6233594.973206532) | [Example](https://pulsgeo.miljoeportal.dk/geoserver/wfs?REQUEST=GetFeature&SERVICE=WFS&VERSION=1.0.0&Typename=puls:Renseanlaegnedlagt&BBOX=257261.69844020798,5904506.065857885,862738.301559792,6495493.934142115&maxFeatures=5)|
| Renseanlæg: Udløb | Indeholder data om renseanlæg og deres udløb (både aktive og nedlagte; laget er ikke opdelt) | [Example](https://pulsgeo.miljoeportal.dk/geoserver/wms?REQUEST=GetMap&SERVICE=WMS&VERSION=1.3.0&FORMAT=image%2Fpng&STYLES=&TRANSPARENT=TRUE&LAYERS=puls%3ARenseanlaegudloeb&WIDTH=673&HEIGHT=779&CRS=EPSG%3A25832&BBOX=484092.9818218718%2C6151105.993615708%2C555320.3387614393%2C6233594.973206532) | [Example](https://pulsgeo.miljoeportal.dk/geoserver/wfs?REQUEST=GetFeature&SERVICE=WFS&VERSION=1.0.0&Typename=puls:Renseanlaegudloeb&BBOX=257261.69844020798,5904506.065857885,862738.301559792,6495493.934142115&maxFeatures=5)|

## Layer names and default styles
| Name | Active layer / style | Closed (nedlagt) layer / style | `Closed` on the active layer | `Closed` on the nedlagt layer |
|--|--|--|--|--|
| Regnbetingede Udløb: Stamdata | `puls:Regnbetingedeudloeb` / `Outfalls` | `puls:Regnbetingedeudloebnedlagt` / `OutfallsClosed` | `Aktivt` | `Nedlagt d. dd.mm.yyyy` |
| Akvakulturanlæg: Stamdata | `puls:Akvakulturanlaeg` / `AquaculturePlants` | `puls:Akvakulturanlaegnedlagt` / `AquaculturePlantsClosed` | `Aktivt` | `Nedlagt d. dd/mm/yyyy` |
| Badevand: Stamdata | `puls:Badevand` / `BathingWater` | `puls:Badevandnedlagt` / `BathingWaterClosed` | empty (null) | dateTime (UTC) |
| Kontrolstation: Stamdata | `puls:Kontrol` / `Control` | `puls:Kontrolnedlagt` / `ControlClosed` | empty (null) | dateTime (UTC) |
| Renseanlæg: Stamdata | `puls:Renseanlaeg` / `Wwtps` | `puls:Renseanlaegnedlagt` / `WwtpsClosed` | `Aktivt` | `Nedlagt d. dd/mm/yyyy` |
| Renseanlæg: Udløb | `puls:Renseanlaegudloeb` / `Wwtpoutlets` | — not split | `WwtpClosed`: `Aktivt` or `Nedlagt d. …` | — |

`Closed` is text on Regnbetingede Udløb, Akvakulturanlæg and Renseanlæg (note the different date separator on Regnbetingede Udløb), and a `dateTime` on Badevand and Kontrolstation. The `dateTime` is stored in UTC, so midnight Danish time reads as `22:00Z` / `23:00Z` on the day before.

# **Regnbetingede Udløb: Stamdata**
 ## Attributes
The same attributes are published on `puls:Regnbetingedeudloeb` (active) and `puls:Regnbetingedeudloebnedlagt` (closed).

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
| Closed | string | Nej | `Aktivt` on the active layer, `Nedlagt d. dd.mm.yyyy` on the nedlagt layer |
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
| DocumentUrl | string | Nej |  |
| MixingZone | double | Nej | Blandingszonens **diameter** i meter |
| MixingZoneArea | Polygon | Nej | Blandingszonen som polygon — cirkel om `Position` med radius `MixingZone` / 2. Tom (null) når `MixingZone` er tom eller 0 |

## Indications — active layer `puls:Regnbetingedeudloeb` (Outfall types based on SewerStructure)
<img width="356" height="144" alt="legend_Regnbetingedeudloeb" src="https://github.com/user-attachments/assets/92a08ac2-8cb6-4149-917c-a87ea983e48c" />

- Seperat regnvand uden bassin: SewerStructure = 1.
- Seperat regnvand med bassin: SewerStructure = 2.
- Overløbsbygværk uden bassin: SewerStructure IN (3, 4).
- Overløbsbygværk med bassin: SewerStructure IN (5, 6, 7, 8, 9, 10).
- Andet: Others will be categorized in Andet.
- Standardiseret angivelse af blandingszone: a blue unfilled circle is drawn around the outfall when `MixingZone` is set. It is only rendered when zoomed in closer than scale 1:11.427.

## Indications — nedlagt layer `puls:Regnbetingedeudloebnedlagt`
<img width="342" height="120" alt="legend_Regnbetingedeudloebnedlagt" src="https://github.com/user-attachments/assets/27f3e63c-6f2b-41e3-9692-f9cdd4097d87" />

Same outfall types as the active layer, drawn as unfilled symbols:

- Seperat regnvand uden bassin (nedlagt): SewerStructure = 1.
- Seperat regnvand med bassin (nedlagt): SewerStructure = 2.
- Overløbsbygværk uden bassin (nedlagt): SewerStructure IN (3, 4).
- Overløbsbygværk med bassin (nedlagt): SewerStructure IN (5, 6, 7, 8, 9, 10).
- Andet (nedlagt): Others will be categorized in Andet.
- The blandingszone circle is drawn for closed outfalls too, with the same rule as the active layer.

# Akvakulturanlæg: Stamdata
## Attributes
The same attributes are published on `puls:Akvakulturanlaeg` (active) and `puls:Akvakulturanlaegnedlagt` (closed).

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
| DocumentUrl | string | Nej |

## Indications (based on their activeness):
| Active layer `puls:Akvakulturanlaeg` | Nedlagt layer `puls:Akvakulturanlaegnedlagt` |
|--|--|
| <img width="67" height="24" alt="legend_Akvakulturanlaeg" src="https://github.com/user-attachments/assets/48cce187-0e4d-4756-a270-d3e2baabb63f" /> | <img width="88" height="24" alt="legend_Akvakulturanlaegnedlagt" src="https://github.com/user-attachments/assets/1604dd8e-3afe-40e4-83dd-aae6e63db1be" /> |
| Aktiv: The plant is still active | Nedlagt: The plant has been closed |

# **Badevand: Stamdata**
 ## Attributes
The same attributes are published on `puls:Badevand` (active) and `puls:Badevandnedlagt` (closed).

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

## Indications — active layer `puls:Badevand` (based on their latest classification):
<img width="147" height="120" alt="legend_Badevand" src="https://github.com/user-attachments/assets/b1d98479-f1b6-44b6-932c-3959f52c899a" />)

- Udmærket: Excellent
- God: Good 
- Tilfredsstillende: Sufficient
- Ringe: Poor
- Utilgængelig: Unavailable

## Indications — nedlagt layer `puls:Badevandnedlagt`:
<img width="88" height="24" alt="legend_Badevandnedlagt" src="https://github.com/user-attachments/assets/53072ddd-32db-4641-b348-4c517818cb9a" />

- Nedlagt: Closed down

# **Kontrolstation: Stamdata**
 ## Attributes
The same attributes are published on `puls:Kontrol` (active) and `puls:Kontrolnedlagt` (closed).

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
| ReportUrl | string | Nej |
| ProfileUrl | string | Nej |
| WaterType | string | Ja |
| BlueFlag | boolean | Ja |
| Closed | datetime | Nej |
| BathingPoint| boolean | Ja |
| WinterBathingPoint| boolean | Ja |
| HandicapAccess| boolean | Ja |

## Indications (based on their activeness):
| Active layer `puls:Kontrol` | Nedlagt layer `puls:Kontrolnedlagt` |
|--|--|
| <img width="67" height="24" alt="legend_Kontrol" src="https://github.com/user-attachments/assets/bbf6add3-5adf-4ee3-8185-61003b1a783e" /> | !<img width="88" height="24" alt="legend_Kontrolnedlagt" src="https://github.com/user-attachments/assets/36a013f9-0b2a-4cb5-b71a-a3d1510fd534" /> |
| Aktiv: The station is still active | Nedlagt: The station has been closed |

# Renseanlæg: Stamdata
## Attributes
The same attributes are published on `puls:Renseanlaeg` (active) and `puls:Renseanlaegnedlagt` (closed). These layers have no id attribute; use the feature id (`gml:id`).

| Name | Type | Required |
|--|--|--|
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
| DocumentUrl | string | Nej |

## Indications (based on their activeness):
| Active layer `puls:Renseanlaeg` | Nedlagt layer `puls:Renseanlaegnedlagt` |
|--|--|
| <img width="67" height="24" alt="legend_Renseanlaeg" src="https://github.com/user-attachments/assets/87d2f2b3-9f73-4d6f-a1d1-c6b8c40e1133" />| <img width="88" height="24" alt="legend_Renseanlaegnedlagt" src="https://github.com/user-attachments/assets/58e06163-a005-49a6-873c-f0c26d1b326c" /> |
| Aktiv: The plant is still active | Nedlagt: The plant has been closed |


# Renseanlæg Udløb
Not split: `puls:Renseanlaegudloeb` holds the outlets of both active and closed plants (`WwtpClosed`).

## Attributes
| Name | Type | Required | Values |
|--|--|--|--|
| WwtpId | string | Ja | |
| WwtpName | string | Ja | |
| WwtpPosition | Point | Ja | Default geometry |
| WwtpAuthority | string | Nej | |
| WwtpDesignedCapacity | int | Ja | |
| WwtpAuthorizedLoad | int | Nej | |
| WwtpTreatmentType | string | Nej | |
| WwtpAuthorizedLoadInterval | string | Nej | |
| WwtpOwner | string | Nej | |
| WwtpStarted | date | Ja | |
| WwtpClosed | string | Nej | `Aktivt` / `Nedlagt d. dd/mm/yyyy` |
| WwtpDischargeType | string | Nej | |
| WwtpLatestDischargeYear | int | Nej | |
| WwtpLatestDischargeVolume | int | Nej | |
| WwtpLatestDischargeCod | int | Nej | |
| WwtpLatestDischargeBod | int | Nej | |
| WwtpLatestDischargeNitrogen | int | Nej | |
| WwtpLatestDischargePhosphor | double | Nej | |
| OutletId | string | Ja | |
| Name | string | Ja | Name of the outlet |
| OutletPosition | Point | Ja | |
| WaterArea | string | Ja | |
| Active | boolean | Ja | |
| LastEdited | dateTime | Ja | |
| WwtpOutletLine | LineString | Nej | Line from the plant to the outlet, cut at the edge of the blandingszone. Empty (null) when the plant lies inside the blandingszone |
| MixingZone | double | Nej | Blandingszonens **diameter** i meter |
| MixingZoneArea | Polygon | Nej | Blandingszonen som polygon — cirkel om `OutletPosition` med radius `MixingZone` / 2. Tom (null) når `MixingZone` er tom eller 0 |


## Indications:
<img width="866" height="147" alt="image" src="https://github.com/user-attachments/assets/949787a4-d861-4346-921d-3eebc69ef2a4" />
