# ActiveCampaign — capability map

The ActiveCampaign surface, baked into this overlay so every skill knows the
whole platform without re-discovering it. Verified 2026-05-19.

ActiveCampaign positions itself as a **Customer Experience Automation (CXA)**
platform: email marketing + marketing automation + a sales CRM, on one contact
database. This overlay drives it through two channels — the **API v3** and the
**official Remote MCP server** — and, above both, ActiveCampaign's own
**Active Intelligence** AI agents.

## 1. The platform surface

| Area | What it holds | 7+1 layer |
|---|---|---|
| **Contacts** | the contact database — fields, tags, list membership, scores, event history | L5 |
| **Lists** | subscription lists; the consent + sending-permission boundary | L5 |
| **Tags** | free-form contact labels — behaviour, source, segment, lifecycle stage | L5 |
| **Custom fields** | structured contact / deal / account attributes | L5 |
| **Segments** | dynamic audiences computed from fields, tags, behaviour | L5 |
| **Campaigns** | broadcast + automated emails; A/B; the email designer | L6 / L7 |
| **Automations** | the visual automation builder — triggers, conditions, waits, goals, actions | L5 |
| **Deals / CRM** | pipelines, deal stages, tasks, owners, deal custom fields | L3 |
| **Scoring** | contact scores and deal scores from rules + behaviour | L3 / L5 |
| **Forms** | signup / lead-capture forms and landing pages | L4 |
| **Ecommerce** | store / order data, attribution, abandoned-cart, revenue reporting | L3 |
| **Site & event tracking** | on-site behaviour and custom events feeding automations | L5 |
| **Messages & templates** | reusable email content blocks and templates | L6 |
| **Accounts** | B2B account records linking multiple contacts | L3 |
| **Reports** | campaign, automation, deal, attribution, and deliverability reporting | measurement |

> The API v3 covers all of the above. The Remote MCP server covers a working
> subset — see §3.

## 2. Active Intelligence — the AI agents

Active Intelligence reached **general availability for all plans and partner
accounts in October 2025** (first launched May 2025 to Enterprise/Professional).
ActiveCampaign shipped **34+ AI capabilities** across 2025. The ones this
overlay drives:

| Agent / feature | What it does | Driven by |
|---|---|---|
| **Segment builder agent** | builds an audience segment from a plain-language description of the ideal customer | `aos-activecampaign-segment-build` |
| **Automation builder agent** | builds a marketing automation from a prompt — triggers, conditions, waits, goals | `aos-activecampaign-automation-design` |
| **Goal-from-prompt** | turns a stated business goal into an automation goal + structure | `aos-activecampaign-automation-design` |
| **Email personalization** | personalizes email content at scale without manual tagging | `aos-activecampaign-campaign-draft` |
| **Form generator** | generates a conversion-optimized form from a single sentence | `aos-activecampaign-audit` (recommends), `aos-activecampaign-segment-build` |
| **Performance Intelligence** | continuously benchmarks campaigns/automations against billions of platform signals; flags over/under-performance and the creative/timing/audience factors behind it | `aos-activecampaign-performance` |
| **Predictive sending / content** | predicts the best send time and content per contact | `aos-activecampaign-campaign-draft`, `aos-activecampaign-automation-design` |
| **Agent-to-user AI** (Spring 2026) | AI autonomously surfaces insights and recommendations from performance signals | `aos-activecampaign-performance` |
| **Brand-voice personalization** (Spring 2026) | tunes Active Intelligence output to a business's brand voice and priorities | `aos-activecampaign-calibrate` feeds this |
| **Cross-agent paste-ready brief** | the schema-strict, paste-ready prompt that drives whichever AC AI agent (automation builder, segment builder, form generator, goal-from-prompt) | `aos-activecampaign-brief-ai` |

**The overlay's thesis.** A bare MCP connection lets Claude *ask* these agents
things. These skills instead *direct* them: each skill composes AOS brand
intelligence — `brand/` (ICP, OFFER, POSITIONING), `content-system/` (voice,
patterns) — into a precise, AOS-governed spec, then issues that spec as the
agent's instruction. The skill is the prompt.

## 3. Access channels

### Remote MCP server (primary)

- Official, launched October 2025, available on **all plan tiers**.
- The Remote MCP URL is **unique per ActiveCampaign account** — copied from
  Settings → Developer. It cannot be hard-coded; see `connector-activecampaign.md`.
- Confirmed MCP capabilities: create/update/add **contacts**; view and create
  **tags** (organized by category); create **custom fields**; view **automation**
  performance, add contacts to automations, trigger automations; retrieve
  **campaign** performance and newsletter analytics; manage **lists**.
- Treat the MCP toolset as the live source of truth — enumerate the tools
  actually present in the session before relying on a capability (`aos-activecampaign-connect`
  does this).

### API v3 (fallback / depth)

- REST + JSON, organized around resources (`developers.activecampaign.com`).
- Covers the **full** surface in §1 — including deals/pipelines, scoring, forms,
  ecommerce, and reports that the MCP subset may not yet expose.
- Used when a skill needs depth the MCP server does not yet reach. Per the AOS
  pluggable-adapter stance, prefer the MCP connector; fall back to the API only
  for genuinely missing capability, and say so in the deliverable.

## 4. Known limitations / watch-items

- **MCP subset < API surface.** Deal-pipeline depth, scoring config, and some
  reports may require the API. `aos-activecampaign-connect` records what the live session
  can actually reach.
- **Per-account MCP URL** — no central endpoint; connector setup is per client.
- **Plan-gated depth.** Some Active Intelligence and reporting depth varies by
  ActiveCampaign plan tier. Skills degrade and flag rather than assume.
- **Privacy.** Skills operate on aggregates (counts, rates, shares). They do not
  enumerate or export individual contact records.

## Sources

- ActiveCampaign — AI MCP: <https://www.activecampaign.com/platform/ai-mcp>
- Connect ActiveCampaign to Claude: <https://help.activecampaign.com/hc/en-us/articles/23711568500892>
- Get started with the MCP Server: <https://help.activecampaign.com/hc/en-us/articles/22566179229596>
- API v3 reference: <https://developers.activecampaign.com/reference/overview>
- Active Intelligence GA + agents + Remote MCP (BusinessWire, 2025-10-21):
  <https://www.businesswire.com/news/home/20251021553665/en/>
- ActiveCampaign extends AI with context and scale (MarTech):
  <https://martech.org/activecampaign-extends-its-ai-capabilities-with-context-and-scale/>
