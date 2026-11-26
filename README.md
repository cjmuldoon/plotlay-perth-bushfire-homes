# How many of the homes added across Greater Perth stand on land mapped as bush fire prone?

About **11,600 of the 64,600 homes** added across Greater Perth between the 2016 and 2021
Census (18.0%) stand on land Western Australia now designates as bush fire prone. Homes on that
land grew by 9.3% between the two Census nights, against 7.6% elsewhere. In 2021,
15.5% of Greater Perth's homes were on it.

Two thirds of the added homes on prone land (7,809) are in Planning Area 1, the built-up suburbs of the
Swan Coastal Plain where fewer planning requirements apply. The rest (3,788) are in Area 2.

Made with [Plotlay](https://www.getplotlay.com/showcase/perth-bushfire-homes/): open the
[interactive map](https://app.plotlay.io/?example=perth-bushfire-homes&as=client) (no account needed).

![Homes added on bush fire prone land, by suburb](visuals/madded_16x9.png)

## What the numbers are

- **Homes** are the dwellings in the ABS mesh block counts of the 2016 and 2021 Census. The ABS adjusts small counts
  slightly to protect privacy, and the mesh block totals (882,987 in 2021) run about 4% above the private dwellings in
  the Census profile for Greater Perth (851,322), which are counted differently. Added means the net change in each mesh
  block between the two nights.
- **Greater Perth** is the ABS capital city area (GCCSA 5GPER). It takes in Mandurah and Murray from the Peel region.
- **On bush fire prone land**: each mesh block's homes are split by the share of its G-NAF address points (August 2026)
  inside the prone area. A mesh block with no address point uses the share of its area.
- **One map for both nights.** The December 2025 designation (OBRM-026) is used for 2016 and 2021. Land cleared for an
  estate since can have left the map; homes beside kept bush can have joined it.
- **Designated prone is not a measure of risk.** The map shows where bush fire prone vegetation is and the 100 m round
  it. It does not show hazard levels, and nothing here says how any home would fare in a fire. For one property, use
  the state's [Map of Bush Fire Prone Areas](https://maps.slip.wa.gov.au/landgate/bushfireprone).
- The 2026 Census was taken in August 2026; its counts are due in 2027.

## By council (the ten with the most added on prone land)

| Council | Homes added | On prone land | Share |
|---|---:|---:|---:|
| Cockburn | 5,766 | 1,572 | 27.3% |
| Wanneroo | 7,611 | 1,550 | 20.4% |
| Swan | 8,072 | 1,529 | 18.9% |
| Armadale | 4,350 | 1,140 | 26.2% |
| Rockingham | 3,996 | 1,007 | 25.2% |
| Kwinana | 2,395 | 961 | 40.1% |
| Serpentine-Jarrahdale | 1,546 | 799 | 51.7% |
| Mandurah | 3,406 | 690 | 20.3% |
| Gosnells | 2,690 | 639 | 23.8% |
| Kalamunda | 658 | 339 | 51.5% |

## By suburb (the ten with the most)

| Suburb | Homes added | On prone land | Share |
|---|---:|---:|---:|
| Baldivis | 2,127 | 646 | 30.4% |
| Byford | 1,108 | 542 | 48.9% |
| Wellard | 1,584 | 462 | 29.2% |
| Success | 503 | 332 | 66.0% |
| Wandi | 440 | 322 | 73.2% |
| Ellenbrook | 728 | 301 | 41.3% |
| Hilbert | 848 | 300 | 35.4% |
| Hammond Park | 730 | 267 | 36.6% |
| Yanchep | 773 | 267 | 34.5% |
| Southern River | 702 | 257 | 36.6% |

## What is here

| Path | What |
|---|---|
| `data/tables/mesh_blocks.csv` | Every Greater Perth mesh block (2021): dwellings in 2016 and 2021, address points in and out of the prone area, the share used, homes on prone land |
| `data/tables/suburbs.csv`, `councils.csv` | The same summed by ABS suburb (SAL 2021) and council (LGA 2021) |
| `data/tables/summary.json` | The totals quoted here and on the showcase page |
| `data/geometry/` | Suburbs and councils as exported from Plotlay (GeoJSON, TopoJSON for Power BI's Shape Map, CSV with WKT for Azure Maps), and the prone areas cut to Greater Perth, simplified by 5 m |
| `python/perth_bushfire_homes.ipynb` | A notebook that reads `data/` and works out every number again |
| `powerbi/` | A Power BI Project (`PerthBushfireHomes.pbip`): the suburbs on a Shape Map, the councils, the totals; steps in `OPEN-ME.md` |
| `visuals/` | The charts and map pictures, made in Plotlay |

## Method

1. ABS mesh blocks (ASGS Edition 3) in Greater Perth: 27,112. 2021 dwelling counts joined by code; 2016
   counts moved onto 2021 mesh blocks with the ABS correspondence (`CG_MB_2016_MB_2021`, ratio from 2016 to 2021).
2. The bush fire prone areas (DFES, OBRM-026, designated 13 December 2025) read from the state's public map service,
   made valid and cut to Greater Perth: 4,726 km² of its 6,417 km² (74%).
3. G-NAF principal address points in Greater Perth (1,164,313; 184,107 inside the prone area) counted in
   each mesh block, in and out of the prone area and in Planning Area 1.
4. Homes on prone land in a mesh block = its dwellings x its share of address points inside. Summed by suburb and
   council by where each mesh block's inside point falls.
5. In Plotlay: the ABS suburbs and councils within Greater Perth loaded as data layers, the tables linked by ABS code,
   the two Census nights linked as a time series for the time slider and a 2016 against 2021 swipe, the prone areas
   taken from the file and coloured by planning area, then the charts, map pictures and a one-page brief.

## Sources and licences

- Bush Fire Prone Areas (OBRM-026), Department of Fire and Emergency Services, Western Australia, designated 13 December
  2025. [data.gov.au](https://data.gov.au/data/dataset/bushfire-prone-areas-obrm-026). CC BY 3.0 AU.
- Census of Population and Housing: mesh block counts, 2016 and 2021; ASGS Edition 3 mesh blocks, suburbs and
  localities, local government areas and greater capital city areas; mesh block correspondence 2016 to 2021. Australian
  Bureau of Statistics. CC BY 4.0.
- G-NAF, August 2026. Incorporates or developed using G-NAF © Geoscape Australia licensed by the Commonwealth of
  Australia under the Open Geo-coded National Address File (G-NAF) End User Licence Agreement. Only counts of address
  points are published here.
- The map pictures in `visuals/` are drawn over Plotlay's base map made from OpenStreetMap (© OpenStreetMap
  contributors, ODbL). No OpenStreetMap data is in `data/`.

Code: MIT (`LICENSE`). Data we made: CC BY 4.0 (`LICENSE-DATA`). See `NOTICE`.

This is independent work with open data, not endorsed by DFES, the ABS or Geoscape Australia, and not advice about any
property.
