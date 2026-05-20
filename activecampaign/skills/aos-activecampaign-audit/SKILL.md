---
name: aos-activecampaign-audit
description: Full ActiveCampaign account audit against AOS best practice — list hygiene, tag-taxonomy sprawl, automation coverage, deliverability signals, segment and scoring quality. Produces a scored findings document and RECs into the ontology. Trigger on "audit my ActiveCampaign", "is my ActiveCampaign set up well", "ActiveCampaign health check".
scope: int-company
flavor: [company, advanced, internal]
class: intelligence
domain: diagnostic
layer: [L5]
client-scope: single-client
version: 0.1.0
owner: arcanian
allowed-tools: [Read, Grep, Glob, Bash, Write]
overlay: true
overlay-product: activecampaign
overlay-mode: add
requires-core: ">=0.40.0"
args-hint: "(no args — operates on the granted folder; uses the activecampaign connector when present)"
inputs:
  - AOS_CONFIG.md
  - client/CLIENT_CONFIG.md
  - brand/ (ICP, OFFER, POSITIONING — the audit reads the account against the strategy)
  - deliverables/<YYYY-MM>/activecampaign-account-map.md (the aos-activecampaign-connect preflight)
  - ontology/findings/ + ontology/recommendations/ (dedup before emitting)
  - inbox/**/*.md (account exports, deliverability reports)
  - activecampaign MCP tools (when the connector is present)
outputs:
  - deliverables/<YYYY-MM>/activecampaign-audit.md (the scored audit)
  - ontology/findings/FND-NNN-*.md
  - ontology/recommendations/REC-NNN-*.md
preflight:
  - client-config
  - aos-activecampaign-connect
connector:
  name: activecampaign
  required: false
  degrades: true
ontology:
  consumes: [FND, REC, Layer, Goal]
  emits: [FND, REC]
privacy:
  enumerates-accounts: false
  cross-client-reads: false
safety:
  mode: mutates-state
  requires_confirmation: true
tags: [activecampaign, audit, diagnostic, deliverability, list-hygiene, L5]
---

## Data access

This skill's data lives in the **granted folder** — one client's folder, the working directory. Resolve zones per `docs/data-access-router.md` and the `AOS_CONFIG.md` manifest. Never hard-code paths. Client identity is read from `client/CLIENT_CONFIG.md` and `AOS_CONFIG.md`.

## Language

Resolve `communication-language` and `content-language` from `AOS_CONFIG.md` (per `docs/language-context.md`). Talk to the user in `communication-language`; write client-facing artifacts in `content-language`.

## Purpose

Audit a client's ActiveCampaign account against AOS best practice and produce a
**scored findings document**: where the account is healthy, where it leaks
value, and what to fix. The audit is a *diagnosis* — it does not change the
account. The fixes are downstream (`aos-activecampaign-taxonomy`, `aos-activecampaign-lifecycle-map`,
`aos-activecampaign-automation-design`, and the rest).

**Posture:** Discovery, not pronouncement. Show the arithmetic — engagement
rates, dormant share, automation coverage percentages. Tag every evidence item
(`[DATA]`, `[OBSERVED]`, `[STATED]`, `[INFERRED]`). End with *"What did we get
wrong? What's missing?"*

## Connector — activecampaign (graceful degradation)

Connector-gated on `activecampaign` (see `docs/connector-activecampaign.md`).

- **Connector present** → pull list sizes and engagement, tag and field
  inventories, automation activity, campaign performance, deliverability
  signals. Tag `[DATA]`.
- **Connector absent** → **degrade, do not fail.** Audit from the
  `aos-activecampaign-connect` account map and `inbox/` exports; flag a "Data gap —
  ActiveCampaign not connected" callout and lower causal confidence on metric-
  dependent findings.

Never invent rates, list sizes, or counts.

## The audit dimensions

| Dimension | What good looks like |
|---|---|
| **List hygiene** | low dormant share; clear sunset policy; consent boundary intact |
| **Tag taxonomy** | a disciplined, documented scheme — not free-form sprawl |
| **Custom fields** | structured, used, not duplicated; cover ICP-relevant attributes |
| **Automation coverage** | every lifecycle stage has an automation (welcome, nurture, win-back, post-purchase, churn-risk) |
| **Segmentation** | dynamic segments tied to the ICP, not ad-hoc one-off lists |
| **Deliverability** | authenticated sending domain; healthy engagement; low complaint/bounce |
| **Scoring** | contact/deal scores that reflect real intent, actually used in automations |
| **Active Intelligence use** | the AI agents in use where they add leverage |

Each dimension is scored (e.g. red / amber / green with a short rationale). The
detailed scoring bands live inline in this skill — refine them after real runs.

## Process

### Step 0 — Preflight

1. Confirm the granted-folder root; read `AOS_CONFIG.md`.
2. Verify `client/CLIENT_CONFIG.md`. If absent → `aos-onboard`.
3. Read the `aos-activecampaign-connect` account map. If none exists, run `aos-activecampaign-connect`
   first (or inline its connector check).
4. Scan `brand/` — the audit reads the account *against the strategy*: a tag
   scheme is only "good" if it serves this ICP.

### Step 1 — Score each dimension

Walk the eight dimensions above. For each, gather the evidence (live MCP data or
degraded local material), compute the arithmetic, assign a score, and write the
rationale. Call out the **single worst dimension**.

### Step 2 — Emit findings and RECs

For each substantive finding write an `FND` to `ontology/findings/`; for each
fix direction write a `REC` to `ontology/recommendations/` (frontmatter per
`ontology/README.md`, `layer: L5`, `source: aos-activecampaign-audit`). **Dedup first** —
scan existing FNDs/RECs and supersede or reference rather than duplicate.

### Step 3 — Synthesise

Write `deliverables/<YYYY-MM>/activecampaign-audit.md` — the scorecard, the worst
dimension, the prioritised fix list mapped to the downstream `aos-activecampaign-*` skill
that executes each fix. Present the draft — Accept / Revise / Regenerate.

## Output Sections

- Context used + connector status
- Scorecard — eight dimensions, each scored with rationale and arithmetic
- The worst dimension, called out
- Findings — each with evidence class and confidence
- Prioritised fixes — each mapped to its downstream skill
- **What did we get wrong? What's missing?**

## Provenance

Every artifact carries the **standard provenance block** — see
`docs/artifact-versioning.md` §1. Stamp `generated_by`, `skill_version`,
`generated_date`, `aos_schema`; read versions at write time.

## Hard Rules

1. **Audit, don't change.** No writes to ActiveCampaign — produce findings + RECs.
2. **Degrade, never fail** when the connector is absent; flag the gap.
3. Never claim causality from a single report — triangulate.
4. Score against *this client's strategy*, not a generic ideal.
5. **Privacy** — audit in aggregate; never enumerate or export contacts.
6. Single client — operate only within the granted folder.
7. Write to `deliverables/` + `ontology/`, never to `brand/`.

## Integration

- **Upstream:** `aos-activecampaign-connect` (the account map); `aos-route-question` routes
  ActiveCampaign health questions here; core `aos-diagnose-lifecycle` when its
  L5 pass points at the email platform.
- **Downstream:** the RECs route to `aos-activecampaign-taxonomy`, `aos-activecampaign-lifecycle-map`,
  `aos-activecampaign-automation-design`, `aos-activecampaign-segment-build`, `aos-activecampaign-pipeline`.

## Versioning

- **v0.1.0** — initial build. The scoring bands need calibration after real audits.

**What did we get wrong? What's missing?**
