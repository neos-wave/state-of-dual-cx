# State of Dual CX — Mode 3/4 Readiness Across 100 Brands

**Published:** March 2026
**Edition:** 1.0.0
**Author:** Maria McCann, [Neos Wave](https://neoswave.com)
**Citation (DOI):** [10.5281/zenodo.20475323](https://doi.org/10.5281/zenodo.20475323)
**Full Report (PDF, free):** [neoswave.com/state-of-dual-cx](https://neoswave.com/state-of-dual-cx/)
**Standard Referenced:** [The Service Handshake v1.1](https://doi.org/10.5281/zenodo.19046746) (CC BY 4.0)

---

## Headline finding

**Zero brands out of 100 are Mode 3/4 Service Handshake ready.**

73% of brands have operational Mode 2 (human-to-AI) infrastructure. 57% are Mode 4 candidates. None has published a declaration of how to receive a consumer AI agent.

This isn't a technology gap. It's a design gap.

| Metric | Count | % |
|--------|-------:|---:|
| Brands audited | 100 | — |
| Sectors | 17 | — |
| Mode 2 Green | 73 | 73% |
| Mode 4 candidates | 57 | 57% |
| Bots deployed | 76 | 76% |
| AI disclosure visible | 66 | 66% |
| Live chat available | 81 | 81% |
| Developer APIs | 42 | 42% |
| **Mode 3/4 SH-1.1 Ready** | **0** | **0%** |

### Sectors

CX Platform (6) · UK Retail (15) · UK Retail Home/DIY (6) · UK Utilities (10) · UK Telecoms (5) · SaaS (8) · UK Fintech (3) · UK Banking (8) · UK Insurance (6) · UK Travel (8) · UK Delivery/Logistics (5) · UK Media (6) · UK Healthcare (2) · UK Government (3) · UK Property (3) · UK Charity/Advocacy (4) · Public/Regulatory (2)

---

## Repository contents

```
state-of-dual-cx/
├── README.md                       ← you are here
├── LICENSE                         ← CC BY 4.0
├── CITATION.cff                    ← machine-readable academic citation
├── CHANGELOG.md                    ← edition history
├── audit-results-100-brands.csv    ← canonical dataset (100 brands × 24 fields)
├── stats.json                      ← aggregate statistics (legacy summary)
├── data/
│   ├── sectors.csv                 ← 17 sector-level aggregates
│   └── summary.json                ← extended summary, reconciles with the white paper
├── docs/
│   ├── methodology.md              ← how the audit was conducted
│   └── codebook.md                 ← every column, every value, defined
└── charts/
    ├── exposure-map.png            ← Mode 3/4 exposure heatmap
    ├── readiness-cliff.png         ← Mode 2 vs Mode 3/4 comparison
    ├── sector-analysis.png         ← Sector-by-sector metrics
    └── mode4-ranking.png           ← Top 20 Mode 4 candidates
```

---

## How to use the data

```python
import pandas as pd
df = pd.read_csv("audit-results-100-brands.csv")

def available(series):
    """A feature is available when its value is 'yes' or 'login_required'."""
    return series.str.lower().isin(["yes", "login_required"])

print(f"Bots deployed:       {available(df['bot_present']).sum()}/100")
print(f"AI disclosure:       {available(df['ai_disclosure_visible']).sum()}/100")
print(f"Live chat:           {available(df['has_live_chat']).sum()}/100")
print(f"Developer APIs:      {available(df['developer_api']).sum()}/100")
print(f"Mode 4 candidates:   {available(df['mode4_candidate']).sum()}/100")
print(f"Mode 3/4 SH ready:   {available(df['mode34_ready']).sum()}/100")
```

**The counting convention.** A feature is counted as "available" if its value is `yes` OR `login_required`. A feature gated behind login still counts as offered by the brand. This convention is used throughout the white paper and this repository. Full detail in [`docs/methodology.md`](docs/methodology.md) and [`docs/codebook.md`](docs/codebook.md).

---

## How to cite

> McCann, M. (2026). *State of Dual CX — Mode 3/4 Readiness Across 100 UK Brands* (Edition 1). Neos Wave. [https://doi.org/10.5281/zenodo.20475323](https://doi.org/10.5281/zenodo.20475323)

A `CITATION.cff` is included for tools that read it automatically (GitHub citation widget, citation managers, etc.).

---

## Methodology in brief

Light-touch observational assessment of publicly accessible customer service infrastructure, conducted in Q1 2026. All brands evaluated using unauthenticated browser sessions. No brands were contacted. Where login was required, that dependency is recorded as a finding.

Assessed: Mode 2 maturity, bot presence, chat provider, AI disclosure, developer API availability, live chat, Mode 4 candidacy, Mode 3/4 Service Handshake readiness.

Full methodology in [`docs/methodology.md`](docs/methodology.md). Column-by-column definitions in [`docs/codebook.md`](docs/codebook.md).

---

## The Service Handshake

The Service Handshake v1.1 is an open interaction standard for service interactions where one or more parties is an AI agent. It defines how consumer AI agents and brand AI systems should declare capabilities, exchange data, and manage fallback when things go wrong.

- **Standard (DOI):** [10.5281/zenodo.19046746](https://doi.org/10.5281/zenodo.19046746)
- **Schema:** [github.com/neos-wave/service-handshake](https://github.com/neos-wave/service-handshake)

---

## Edition 2

Edition 2 (planned 2026 H2) will widen geography beyond the UK, re-audit the Edition 1 sample for change deltas, introduce sector-specific scorecards, and track adoption of the Service Handshake (or equivalent agent-to-agent protocols).

To be notified, sign up at [neoswave.com/state-of-dual-cx](https://neoswave.com/state-of-dual-cx/).

---

## Licence

The dataset and charts in this repository are published under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Attribution: Maria McCann / Neos Wave.

## Contact

- General: [hello@neoswave.com](mailto:hello@neoswave.com)
- Live sessions and workshops: [dualcx.com](https://dualcx.com)
- Neos Wave: [neoswave.com](https://neoswave.com)
