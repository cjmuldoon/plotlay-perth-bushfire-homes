# Opening the Power BI report

`PerthBushfireHomes.pbip` is a Power BI Project: the report (`PerthBushfireHomes.Report`, PBIR format) and the semantic model (`PerthBushfireHomes.SemanticModel`, TMDL) saved as text, so the repo can show every change. Power BI Desktop opens it like a `.pbix`.

## What you need

- Power BI Desktop for Windows, a recent version (2026). If Desktop is older than about mid 2025, turn on **File, Options and settings, Options, Preview features, Power BI Project (.pbip) save option** and **Store reports using enhanced metadata format (PBIR)**, then restart Desktop.
- The repo folder on the Windows machine.

## Open it

1. In Windows, open File Explorer and go to the repo's `powerbi` folder.
2. Double-click `PerthBushfireHomes.pbip`, or in Desktop: **File, Open report, Browse reports**, file type *Power BI project files (\*.pbip)*.
3. The visuals are empty the first time. Select **Refresh** on the Home ribbon.
   - By default the data is read from the repo's public copy on GitHub (`DataFolder` is `https://raw.githubusercontent.com/cjmuldoon/plotlay-perth-bushfire-homes/main/data/`). If Desktop asks how to connect, choose **Anonymous** and **Connect**.
   - To read the files on disk instead: **Home, Transform data, Edit parameters**, set `DataFolder` to the full path of the repo's `data` folder **ending with a backslash**, then **OK** and **Apply changes**.
   - If Desktop warns about privacy levels, choose **Ignore privacy levels** for this file (all sources are public open data) or set them to Public.
4. Check the numbers (below).

If the report was updated while open, close Power BI and reopen the .pbip rather than using Apply external changes.

## Check the numbers after Refresh

After **Refresh**:

| Page | Card | Should read |
|---|---|---|
| Suburbs | Added on prone land | 11,588 |
| Suburbs | Homes added | 64,577 |
| Suburbs | Share on prone land | 17.9% |
| Suburbs | Of all 2021 homes | 15.5% |

(The suburb table rounds each suburb to whole homes, so its totals can differ from the page's by a few homes (the page's 11,600 and 18.0% come from the mesh blocks unrounded).) On **Suburbs**, Baldivis tops the bar chart (646). On **Councils**, Cockburn tops the first bar chart.

## The map

- **Shape Map** (Suburbs page). The custom map is saved inside the report (`PerthBushfireHomes.Report/StaticResources/RegisteredResources/`), a copy of `data/geometry/suburbs.topojson` keyed by the ABS suburb code, so the suburbs draw on open, shaded by the homes added on bush fire prone land. The Shape Map has no base map of its own, so the saved file also carries context: ABS suburbs round the city in a pale ground tone, with the Swan River and the ocean showing as the map's pale blue background. The prone areas themselves are not on the Shape Map (it draws one value per area); they are in `data/geometry/bush_fire_prone_areas_perth_simplified_5m.geojson` for Azure Maps or Python.
- If the map shows the United States instead (an older Desktop can ignore a saved map): select the map, **Format visual**, **Visual**, **Map settings**, **Map type: Custom map**, **Add map type**, and choose `..\data\geometry\suburbs.topojson`. If the Shape Map is not in the Visualizations pane at all, turn it on in **File, Options and settings, Options, Preview features, Shape map visual** and restart Desktop.
- If the Shape Map comes up empty after opening, drag the fields back: Location `Suburbs[code]`, Color saturation `[Added on prone land]`.

## What the numbers are

Homes are the dwellings in the ABS mesh block counts of the 2016 and 2021 Census, split in and out of the bush fire prone area by where each mesh block's G-NAF address points are. Added is the net change between the two nights. The prone areas are the ones designated on 13 December 2025, used for both nights. A bush fire prone designation sets planning and building rules; it is not a measure of risk to any home.
