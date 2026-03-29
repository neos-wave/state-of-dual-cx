# State of Dual CX — Mode 3/4 Readiness Across 100 Brands

**Published:** March 2026  
**Author:** Maria McCann, [Neos Wave](https://neoswave.com)  
**Standard Referenced:** [The Service Handshake v1.1](https://doi.org/10.5281/zenodo.19046746) (CC BY 4.0)  
**Full Report:** [neoswave.com/state-of-dual-cx](https://neoswave.com/state-of-dual-cx/)

---

## Headline Finding

**Zero brands out of 100 are Mode 3/4 Service Handshake ready.**

73% of brands have operational Mode 2 (human-to-AI) infrastructure. 57% are Mode 4 candidates. None has published a declaration of how to receive a consumer AI agent.

## What This Audit Covers

100 UK and global brands across 17 sectors, assessed on publicly observable customer service infrastructure:

| Metric | Count | % |
|--------|-------|---|
| Brands audited | 100 | — |
| Sectors | 17 | — |
| Mode 2 Green | 73 | 73% |
| Mode 4 candidates | 57 | 57% |
| Bots deployed | 76 | 76% |
| AI disclosure visible | 66 | 66% |
| Developer APIs | 42 | 42% |
| **Mode 3/4 SH-1.1 Ready** | **0** | **0%** |

### Sectors

CX Platform (6) · UK Retail (15) · UK Retail Home/DIY (6) · UK Utilities (10) · UK Telecoms (5) · SaaS (8) · UK Fintech (3) · UK Banking (8) · UK Insurance (6) · UK Travel (8) · UK Delivery/Logistics (5) · UK Media (6) · UK Healthcare (2) · UK Government (3) · UK Property (3) · UK Charity/Advocacy (4) · Public/Regulatory (2)

## Repository Contents

```
audit-results-100-brands.csv   # Full dataset — all 100 brands, all fields
stats.json                     # Aggregate statistics
charts/
  exposure-map.png             # Mode 3/4 exposure heatmap
  readiness-cliff.png          # Mode 2 vs Mode 3/4 comparison
  sector-analysis.png          # Sector-by-sector metrics
  mode4-ranking.png            # Top 20 Mode 4 candidates by infrastructure score
```

## Methodology

Light-touch observational assessment of publicly accessible customer service infrastructure, conducted in Q1 2026. All brands evaluated using unauthenticated browser sessions. No brands were contacted. Where login was required, that dependency is recorded as a finding.

Assessed: Mode 2 maturity, bot presence, chat provider, AI disclosure, developer API availability, live chat, Mode 4 candidacy, Mode 3/4 Service Handshake readiness.

## The Service Handshake

The Service Handshake v1.1 is an open interaction standard for service interactions where one or more parties is an AI agent. It defines how consumer AI agents and brand AI systems should declare capabilities, exchange data, and manage fallback when things go wrong.

- **Standard:** [doi.org/10.5281/zenodo.19046746](https://doi.org/10.5281/zenodo.19046746)
- **Schema:** [github.com/neos-wave/service-handshake](https://github.com/neos-wave/service-handshake)

## Licence

The dataset and charts in this repository are published under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Attribution: Maria McCann / Neos Wave.

## Contact

[neoswave.com](https://neoswave.com) · [hello@neoswave.works](mailto:hello@neoswave.works)
