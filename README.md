<p align="center"><img src="assets/banner.svg" width="100%" alt="Roads: 74,691 API endpoints for AI agents. agentpopulation.com."></p>

# Roads API endpoints

**74,691 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 8,501 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Roads_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 74,691.

Selection rule: rows whose title contains one of these words: `road, roads, highway, highways, carretera, route_nationale`; rows of organisations tagged `coursework-org` and rows with test, draft or copy titles are left out.

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Roads_API_Endpoints_AgentPopulation_part01.csv.gz` | 74,691 |
| `data/Roads_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Roads_API_Services_AgentPopulation.csv` | 8,501 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| Virginia Tech (ArcGIS Online) | services2.arcgis.com | 2,380 |
| UC Davis Continuing and Professional Education (ArcGIS Online) | services7.arcgis.com | 1,329 |
| ArcGIS organization YiULsZbgRKmBtdZN | services1.arcgis.com | 1,166 |
| GIS Online at UCLA (ArcGIS Online) | services7.arcgis.com | 553 |
| central.udot.utah.gov | central.udot.utah.gov | 546 |
| Dinoco (ArcGIS Online) | services.arcgis.com | 466 |
| Geospatial Analysis Lab (GsAL) at USF (ArcGIS Online) | services5.arcgis.com | 391 |
| Ontario Ministry of Natural Resources and Forestry (ArcGIS Online) | services1.arcgis.com | 329 |
| HNTB GeoShare (ArcGIS Online) | services.arcgis.com | 308 |
| gis.seattle.gov | gis.seattle.gov | 298 |

## Examples

- [Residential, Commercial and Site Road Permits (May 2023 to Present)](https://data.princegeorgescountymd.gov/resource/245r-4wz8.json?$limit=5) · data.princegeorgescountymd.gov · 2026-12-16
- [Glenara-King George Road](https://services-eu1.arcgis.com/uxqwXDlifIQYKavc/arcgis/rest/services/HRE_MASTER_PLAN_STRATEGY_02_12072025_WFL1/FeatureServer/13/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · City of Harare (ArcGIS Online) · 2026-12-19
- [Park Roads](https://services1.arcgis.com/fBc8EJBxQRMcHlei/arcgis/rest/services/JOTR_Rd_Closures_2026/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · National Park Service (ArcGIS Online) · 2026-12-19
- [Williamsport Comprehensive Road Safety Plan Survey results](https://services.arcgis.com/4qIOeADCgonipFEW/arcgis/rest/services/survey123_6d45b4b775464ea6b7275f64c1a42528_results/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS organization 4qIOeADCgonipFEW · 2026-12-23
- [Hearing2020/Roads\_Base / Roads](https://arcweb.hcad.org/server/rest/services/Hearing2020/Roads_Base/MapServer/9/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · arcweb.hcad.org · 2026-12-25

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 73,361, geojson 622, csv 428, xml 280.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
