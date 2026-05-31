# Codebook

Column-by-column definitions for `audit-results-100-brands.csv`. Every column, every valid value.

## General notes

- **The "available" rule.** A feature is counted as *available* in summary stats when its value is `yes` OR `login_required`. See [`methodology.md`](methodology.md) for the rationale.
- **Case.** Source values are typically capitalised (`Yes`, `No`). Compare case-insensitively. The examples in this codebook and `methodology.md` use `.lower()`.
- **`N/A`.** Used where a field is not applicable (e.g. `chat_provider = N/A` when `has_live_chat = No`).
- **Empty strings** mean "not assessed" or "not visible".

---

## Columns

### `brand_name` (string)

Display name of the audited brand. Examples: `Barclays`, `Royal Mail`, `Citizens Advice`, `Salesforce`.

### `sector` (string, enum)

Sector classification. The 17 sectors used in Edition 1:

`CX Platform` · `Public/Regulatory` · `SaaS` · `UK Banking` · `UK Charity/Advocacy` · `UK Delivery/Logistics` · `UK Fintech` · `UK Government` · `UK Healthcare` · `UK Insurance` · `UK Media` · `UK Property` · `UK Retail` · `UK Retail (Home/DIY)` · `UK Telecoms` · `UK Travel` · `UK Utilities`

(See `data/sectors.csv` for sector-level aggregates.)

### `url` (string)

The primary URL from which the brand was audited.

### `mode2_maturity` (enum: `Green` / `Amber` / `Red`)

Overall maturity of the AI-on-the-brand-side (Customer Human ↔ Brand AI). See methodology for the rubric.

### `has_live_chat` (enum: `Yes` / `No` / `login_required`)

Whether the brand offers a real-time chat interface to customers.

- `Yes` — publicly accessible chat widget on the main site.
- `login_required` — chat is available but only after authentication.
- `No` — no chat infrastructure visible.

**Counts as available** when `Yes` or `login_required`.

### `chat_provider` (string, free text)

Provider of the chat infrastructure where identifiable. Examples: `Zendesk`, `Intercom`, `LivePerson`, `Salesforce (Agentforce)`, `IBM Watson Assistant`, `Custom`. Where the provider is deduced from technical signals, the value includes `inferred`.

### `bot_present` (enum: `Yes` / `No` / `unknown`)

Whether a bot fronts the chat experience.

- `Yes` — a bot greets the user or handles initial triage.
- `No` — only humans handle the chat.
- `unknown` — chat exists but front-line bot presence couldn't be verified without authenticating.

### `bot_name` (string)

Display name of the bot, where one is presented. `N/A` where no bot.

### `ai_disclosure_visible` (enum: `Yes` / `No`)

Whether the brand explicitly discloses to users that they are interacting with an AI.

### `requires_login` (enum: `Yes` / `No` / `login_required`)

Whether the chat or support flow is gated behind authentication. Slight redundancy with `has_live_chat` is intentional: this column makes the gating explicit at the experience level rather than just the channel level.

### `escalation_path_visible` (enum: `Yes` / `No`)

Whether there is a clear, surfaced route to a human agent from the AI/bot experience.

### `developer_api` (enum: `Yes` / `No`)

Whether the brand publishes a documented public API. Internal or partner-only APIs not visible from the public site are not counted.

### `mode4_candidate` (enum: `Yes` / `No`)

Whether the brand has the **foundations** for AI-to-AI service today. The composite test:

- `has_live_chat` is `Yes` or `login_required`, **AND**
- `developer_api` is `Yes`, **AND**
- `ai_disclosure_visible` is `Yes`

A brand is a Mode 4 candidate when all three are present. *Candidate ≠ capable.* It means the building blocks are in place, not that the brand has actually built an AI-to-AI service.

### `has_phone` (enum: `Yes` / `No` / `login_required`)

Whether a phone number is published for customer support.

### `has_help_centre` (enum: `Yes` / `No`)

Whether the brand publishes a structured help centre or knowledge base.

### `has_community` (enum: `Yes` / `No`)

Whether the brand operates a community or peer-help forum.

### `mode3_goals` / `mode3_data` / `mode3_fallback` (each enum: `Green` / `Amber` / `Red`)

The three design dimensions of the Mode 3 (Customer AI ↔ Brand Human) interaction, each rated independently:

- **Goals** — has the brand declared what an arriving AI agent can attempt? Are intents and outcomes scoped?
- **Data** — has the brand declared what data can be exchanged with an AI agent on the customer's behalf?
- **Fallback** — has the brand declared what happens when the agent's request exceeds scope or fails verification?

All three are uniformly `Red` across all 100 brands in Edition 1.

### `mode4_goals` / `mode4_data` / `mode4_fallback` (each enum: `Green` / `Amber` / `Red`)

The same three design dimensions for Mode 4 (Customer AI ↔ Brand AI) interactions. All `Red` across the dataset.

### `mode34_ready` (enum: `Yes` / `No`)

Final composite: does the brand publish a protocol (Service Handshake, MCP server, A2A endpoint, or equivalent) that an arriving AI agent could consume?

`No` across all 100 brands in Edition 1. This is the headline finding.

### `key_observations` (string, free text)

A short qualitative note: things the auditor noticed worth recording — vendor names, distinctive features, structural choices, things missing. Not coded into any aggregate.

---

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

These outputs reconcile to the white paper exactly.
