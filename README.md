# Cyber threat intelligence data

A daily snapshot of what threat reporting covered, from [ThreatCluster](https://threatcluster.io/explore). One folder per day, plus `latest/`.

ThreatCluster reads 30,000+ sources and groups articles about the same incident into clusters. These files are the public 7-day view of that corpus.

## What's in each day

| File | What it holds |
|---|---|
| `explore.json` | Everything below in one object |
| `moving-top.csv` | The most-mentioned actors, malware, CVEs, companies, sectors and countries, last 7 days |
| `moving-rising.csv` | The names whose mentions grew most against the 7 days before |
| `moving-new.csv` | Names first seen this week |
| `countries-mentioned.csv` | Countries named in reporting, last 30 days. Attacker origins count too |
| `countries-ransomware-victims.csv` | Organisations listed as victims on ransomware leak sites, by country, last 30 days. These are the gangs' claims, not confirmed breaches |
| `activity.csv` | Clusters and articles per day, last 30 days |

## Live data

The same files, updated hourly, with options by entity type:

```bash
curl -s "https://threatcluster.io/explore/data/moving.csv?type=ransomware_group&view=rising"
```

See [Explore data as CSV and JSON](https://threatcluster.io/docs/explore-data). For full history, per-story detail and indicators, use the [ThreatCluster API](https://threatcluster.io/about/api-reference). A free key is available.

## Use

Free to use with a link back to https://threatcluster.io/explore. Commercial redistribution needs a licence: see the [terms](https://threatcluster.io/terms).
