<p align="center"><img src="assets/banner.svg" width="100%" alt="Serbia: 201 API endpoints for AI agents. agentpopulation.com."></p>

# Serbia API endpoints

**201 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 9 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Serbia_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 201 rows; the `part` files hold all 201.

Selection rule: rows where `country` is `RS` (the country code of the host, or the region the ArcGIS Online organisation gives for itself).

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Serbia_API_Endpoints_AgentPopulation_part01.csv.gz` | 201 |
| `data/Serbia_API_Endpoints_AgentPopulation_Sample.csv` | 201 |
| `data/Serbia_API_Services_AgentPopulation.csv` | 9 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| radar.ibiss.bg.ac.rs | radar.ibiss.bg.ac.rs | 85 |
| S Projekt (ArcGIS Online) | services-eu1.arcgis.com | 60 |
| GDi Solutions Beograd (ArcGIS Online) | services1.arcgis.com | 30 |
| KRU Hidrodrini (ArcGIS Online) | services8.arcgis.com | 7 |
| PRATISIG CONSULTING SERVICES (ArcGIS Online) | services3.arcgis.com | 6 |
| 77.46.150.200 | 77.46.150.200 | 4 |
| opendata.kosava.cloud | opendata.kosava.cloud | 3 |
| Građevinsko-arhitektonski fakultet, Univerzitet u Nišu (ArcGIS Online) | services-eu1.arcgis.com | 3 |
| Health Emergenct and Epidamic Control (ArcGIS Online) | services3.arcgis.com | 3 |

## Examples

- [ПОЛЕН - API](http://77.46.150.200/api/opendata/concentrations/) · 77.46.150.200 · 2026-12-16
- [RADaR - Digital Repository of Archived Publications of the Institute for Biologi](https://radar.ibiss.bg.ac.rs/oai/request?verb=ListIdentifiers&metadataPrefix=oai_dc&set=col_123456789_4515) · radar.ibiss.bg.ac.rs · 2026-12-16
- [RADaR - Digital Repository of Archived Publications of the Institute for Biologi](https://radar.ibiss.bg.ac.rs/oai/request?verb=ListIdentifiers&metadataPrefix=oai_dc&set=col_123456789_4567) · radar.ibiss.bg.ac.rs · 2026-12-16
- [Гранични прелази](https://services-eu1.arcgis.com/W7hN4gclSgcW02aT/arcgis/rest/services/%D0%A0%D0%B5%D1%84%D0%B5%D1%80%D0%B5%D0%BD%D1%82%D0%BD%D0%B8_%D1%81%D0%B8%D1%81%D1%82%D0%B5%D0%BC__%D0%88%D1%83%D0%BB_2026__WFL1/FeatureServer/12/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · S Projekt (ArcGIS Online) · 2026-12-17
- [group faktori3](https://services1.arcgis.com/Gxmz7xRbJGw9GPUs/arcgis/rest/services/service_08b38afbd7db4266a5dfdbfd1ba680f2/FeatureServer/8/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · GDi Solutions Beograd (ArcGIS Online) · 2026-12-20

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 116, xml 85.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
