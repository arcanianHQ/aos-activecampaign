---
name: aos-activecampaign-pipeline
description: Design or audit an ActiveCampaign sales pipeline — deal stages, deal custom fields, lead and win-probability scoring, and the task automations that move deals. Trigger on "design my ActiveCampaign pipeline", "fix my deal stages", "set up lead scoring", "audit my ActiveCampaign CRM".
scope: int-company
flavor: [company, advanced, internal]
class: intelligence
domain: crm
layer: [L3]
client-scope: single-client
version: 0.1.0
owner: arcanian
allowed-tools: [Read, Grep, Glob, Bash, Write]
overlay: true
overlay-product: activecampaign
overlay-mode: add
requires-core: ">=0.40.0"
args-hint: "(no args — audits or designs the pipeline on the granted folder)"
inputs:
  - AOS_CONFIG.md
  - client/CLIENT_CONFIG.md
  - brand/ (ICP, OFFER — the pipeline must match how this client actually sells)
  - deliverables/<YYYY-MM>/activecampaign-account-map.md
  - deliverables/<YYYY-MM>/activecampaign-taxonomy.md (deal custom-field vocabulary)
  - ontology/findings/ + ontology/recommendations/ (dedup)
  - activecampaign MCP tools (when the connector is present)
outputs:
  - deliverables/<YYYY-MM>/activecampaign-pipeline.md (the pipeline design / audit + scoring spec)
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
tags: [activecampaign, crm, pipeline, deals, scoring, L3]
---

## Data access

This skill's data lives in the **granted folder** — one client's folder, the working directory. Resolve zones per `docs/data-access-router.md` and `AOS_CONFIG.md`. Never hard-code paths. Client identity from `client/CLIENT_CONFIG.md` and `AOS_CONFIG.md`.

## Language

Resolve `communication-language` and `content-language` from `AOS_CONFIG.md` (per `docs/language-context.md`). Talk in `communication-language`; write client-facing artifacts in `content-language`.

## Purpose

Design or audit the client's ActiveCampaign **sales pipeline** — the CRM side of
the platform. A pipeline is only useful if its stages match how the client
actually sells, its scoring reflects real intent, and task automations move
deals without manual chasing. This skill produces the **pipeline design (or
audit) + the scoring spec**.

It diagnoses and designs — building the pipeline live in ActiveCampaign is a
separate, confirmed step.

## Connector — activecampaign (graceful degradation)

Connector-gated on `activecampaign` (see `docs/connector-activecampaign.md`).
Note: deal-pipeline and scoring depth may live in **API v3** beyond the MCP
subset — `aos-activecampaign-connect` records what the live session reaches.

- **Connector present** → read the live pipelines, stages, deal fields, scoring
  rules, and stage-conversion data.
- **Connector absent** → **degrade, do not fail.** Work from the `aos-activecampaign-connect`
  account map and `inbox/`; flag the gap; the design is then a plan to apply.

## What the skill covers

- **Pipeline structure** — one pipeline or several; the case for splitting (e.g.
  new-business vs renewal).
- **Deal stages** — named for *buyer* state, not internal activity; each with a
  clear entry and exit definition; no dead-end or ambiguous stages.
- **Deal custom fields** — the structured attributes a deal needs, from the
  `aos-activecampaign-taxonomy` field vocabulary.
- **Lead / contact scoring** — score rules that reflect genuine intent
  (behaviour, fit), used to prioritise; not vanity points.
- **Win-probability scoring** — where ActiveCampaign's deal scoring / predictive
  win probability applies.
- **Task automations** — the automations that create tasks, move deals, and
  alert owners so the pipeline runs itself.

## Process

### Step 0 — Preflight

1. Confirm the granted-folder root; read `AOS_CONFIG.md`.
2. Verify `client/CLIENT_CONFIG.md`. If absent → `aos-onboard`.
3. Read the `aos-activecampaign-connect` account map and the `aos-activecampaign-taxonomy` field vocabulary.
4. Scan `brand/` — the pipeline must match how *this* client sells (deal size,
   cycle length, who decides).

### Step 1 — Audit or design

If a pipeline exists, audit it against the six areas above — name what is broken
(activity-named stages, dead stages, scoring nobody uses) and show stage-
conversion arithmetic where the connector provides it. If none exists, design
one from `brand/`.

### Step 2 — Scoring spec

Define the lead/contact score rules and the win-probability approach — each rule
tied to a real intent signal, with the point weight and the rationale.

### Step 3 — Emit

Write `deliverables/<YYYY-MM>/activecampaign-pipeline.md` — the design/audit and
the scoring spec. Emit FNDs/RECs (dedup first). Present the draft — Accept /
Revise / Regenerate. **Building it live is a separate, confirmed step.**

## Output Sections

- Context + connector status
- Pipeline — structure, stages (entry/exit definitions), deal fields
- Scoring spec — lead/contact rules + win-probability approach
- Task automations — what runs the pipeline
- Findings (audit mode) — what is broken, with arithmetic
- **What did we get wrong? What's missing?**

## Provenance

Every artifact carries the **standard provenance block** — `docs/artifact-versioning.md` §1.

## Hard Rules

1. **Design/audit, then confirm.** Building the pipeline live in ActiveCampaign
   is a separate, explicitly confirmed step.
2. **Stages name the buyer's state**, not internal activity; every stage has a
   clear entry and exit.
3. **Scoring reflects real intent** — every rule ties to a genuine signal; no
   vanity points.
4. **Degrade, never fail** when the connector is absent; deal depth may need API v3.
5. The pipeline matches how *this* client sells — not a generic template.
6. **Privacy** — work with pipeline structure and aggregate conversion data,
   never individual deal or contact records.
7. Single client — operate only within the granted folder.

## Integration

- **Upstream:** `aos-activecampaign-connect`; `aos-activecampaign-taxonomy` (deal-field vocabulary);
  `aos-activecampaign-audit` (if it flagged the CRM).
- **Downstream:** `aos-activecampaign-automation-design` builds the task automations;
  `aos-activecampaign-performance` reviews stage conversion once live.

## Versioning

- **v0.1.0** — initial build. Scoring weights and stage models need calibration
  across B2B deal types.

**What did we get wrong? What's missing?**
