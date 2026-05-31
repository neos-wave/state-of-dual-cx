# Methodology

A short, honest account of how the State of Dual CX audit was conducted.

## What this audit is

A light-touch, observational audit of publicly accessible customer-service infrastructure across 100 UK-facing brands and 17 sectors. The audit answers one question:

> **How ready is a brand's public service infrastructure for a customer's own AI to arrive and interact with it?**

Readiness is measured against the *Service Handshake* framework — six declaration elements every party should be able to exchange before an interaction begins (Goals, Options & Constraints, Data Permissions, Fallback Rules, Cost Parameters, Authority Level).

## What this audit is not

- **Not a customer satisfaction survey.** No customers were sampled.
- **Not a back-end audit.** No internal systems, enterprise APIs, partner contracts, or non-public protocols were inspected.
- **Not adversarial.** No brands were contacted, load-tested, or stress-tested. Only what a public observer can see.
- **Not longitudinal.** Each brand is a single Q1 2026 snapshot.

## How brands were selected

100 brands across 17 sectors with UK-facing customer service operations. Selection prioritised:

1. Sector breadth (banking, retail, public sector, charity, SaaS, telecoms, healthcare, energy, transport, etc.).
2. Brand prominence within each sector.
3. Mix of in-house and outsourced service models.

The 100-brand list is the canonical artefact of Edition 1.

## How each brand was assessed

For each brand, an auditor visited the public website and recorded values against 24 fields. Full definitions in [`codebook.md`](codebook.md). The high-level signals:

- **`mode2_maturity`** — overall maturity of AI on the brand side (Green/Amber/Red)
- **`has_live_chat`** — chat widget presence (Yes / No / login_required)
- **`chat_provider`** — inferred from page source and known patterns
- **`bot_present`**, **`bot_name`**, **`ai_disclosure_visible`** — bot at the front of chat, its identity, whether it identifies itself
- **`requires_login`** — gated behind authentication?
- **`escalation_path_visible`** — clear human handover?
- **`developer_api`** — documented public API?
- **`mode4_candidate`** — composite signal: live chat + API + AI disclosure all present
- **`mode3_goals` / `mode3_data` / `mode3_fallback`** — three design dimensions for Customer (AI) ↔ Brand (Human), each Green/Amber/Red
- **`mode4_goals` / `mode4_data` / `mode4_fallback`** — same three dimensions for Customer (AI) ↔ Brand (AI), each Green/Amber/Red
- **`mode34_ready`** — has the brand published a protocol (Service Handshake, MCP server, A2A endpoint) for AI agents?
- **`key_observations`** — qualitative note per brand

## The Green / Amber / Red rubric

**For `mode2_maturity`:**

- **Green** — multiple AI-enabled service touchpoints, disclosed, with clear escalation. Operating Mode 2 thoughtfully.
- **Amber** — partial: chat or bot exists but disclosure is patchy, escalation is unclear, or implementation is incomplete.
- **Red** — no AI service infrastructure visible, or what exists is poorly disclosed and dead-ends.

**For Mode 3 and Mode 4 design dimensions:**

- **Green** — the brand has explicitly designed for this interaction mode along this dimension (e.g. a published goal schema for AI agents, documented data permissions for agent-initiated requests, a defined fallback contract).
- **Amber** — partial or implicit: the dimension is addressed for human users but not explicitly for AI agents.
- **Red** — undefined: no public artefact addresses this dimension for this mode.

**All Mode 3 and Mode 4 dimensions are Red across all 100 brands in Edition 1.** This is the headline finding, not a coding error.

## The "available" counting convention

When summarising the dataset, a feature is counted as **available** if its value is `yes` OR `login_required`. A feature gated behind login still counts as offered by the brand — the rationale being that an authenticated user can access it.

Practical consequence: **Live Chat count of 81 = 66 public + 15 login-gated.**

This convention applies to:

- `has_live_chat`
- `bot_present`
- `ai_disclosure_visible`
- `developer_api`
- `mode4_candidate`
- `mode34_ready`
- `has_phone`

It is documented in `data/summary.json` and applied consistently across the white paper and this repository.

## Reproducing the headline summary

```python
import pandas as pd
df = pd.read_csv("audit-results-100-brands.csv")

def available(s):
    return s.str.lower().isin(["yes", "login_required"])

print("Bots deployed:        ", available(df["bot_present"]).sum())            # 76
print("AI disclosure:        ", available(df["ai_disclosure_visible"]).sum())  # 66
print("Live chat:            ", available(df["has_live_chat"]).sum())          # 81
print("Developer APIs:       ", available(df["developer_api"]).sum())          # 42
print("Mode 4 candidates:    ", available(df["mode4_candidate"]).sum())        # 57
print("Mode 3/4 SH ready:    ", available(df["mode34_ready"]).sum())           # 0

print(df["mode2_maturity"].str.lower().value_counts())
# green    73
# amber    25
# red       2
```

All outputs reconcile exactly to the white paper.

## Known limitations

1. **UK-centric.** Non-UK readers should treat findings as indicative of mature digital-service economies, not universal.
2. **Snapshot.** A single Q1 2026 reading. Edition 2 will revisit.
3. **Provider inference.** Where `chat_provider` is marked as inferred, it was deduced from page source, network requests, or UI patterns. Brands using on-premise builds or unusual integrations may be misclassified.
4. **Public surface only.** The audit cannot detect protocols a brand operates privately for partners or large customers.
5. **`mode4_candidate` is a heuristic.** A candidate has the *foundations* (chat + API + disclosure). It does not mean the brand is currently capable of AI-to-AI service — only that the building blocks are in place.

## Next edition

Edition 2 (planned 2026 H2) will:

- Extend coverage beyond the UK.
- Re-audit the Edition 1 sample for change deltas.
- Introduce sector-specific scorecards.
- Track adoption of the Service Handshake (or equivalent agent-to-agent protocols).

To be notified, sign up at [neoswave.com/state-of-dual-cx](https://neoswave.com/state-of-dual-cx/).
