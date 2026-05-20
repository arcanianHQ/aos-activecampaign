---
name: aos-activecampaign-lifecycle-map
description: Map the customer lifecycle to ActiveCampaign automation coverage — which lifecycle stage has an automation and which has a gap (no welcome, no nurture, no win-back, no post-purchase, no churn-risk). Produces a 7+1-layer coverage matrix and a prioritised gap list. Trigger on "lifecycle coverage", "what automations am I missing", "map my ActiveCampaign automations".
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
  - brand/ (ICP, OFFER — the lifecycle is defined by how this client's customers buy)
  - deliverables/<YYYY-MM>/activecampaign-account-map.md
  - ontology/findings/ + ontology/recommendations/ (dedup)
  - activecampaign MCP tools (when the connector is present)
outputs:
  - deliverables/<YYYY-MM>/activecampaign-lifecycle-map.md (the coverage matrix + gap list)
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
tags: [activecampaign, lifecycle, automation, coverage, L5]
---

## Data access

This skill's data lives in the **granted folder** — one client's folder, the working directory. Resolve zones per `docs/data-access-router.md` and `AOS_CONFIG.md`. Never hard-code paths. Client identity from `client/CLIENT_CONFIG.md` and `AOS_CONFIG.md`.

## Language

Resolve `communication-language` and `content-language` from `AOS_CONFIG.md` (per `docs/language-context.md`). Talk in `communication-language`; write client-facing artifacts in `content-language`.

## Purpose

Lay the client's customer lifecycle next to their ActiveCampaign automations and
find the **gaps** — the lifecycle stages with no automation working them. Most
accounts have a welcome series and little else; the value leaks at the stages
nobody automated.

It **diagnoses coverage** — it produces a coverage matrix and a prioritised gap
list. It does not build automations; that is `aos-activecampaign-automation-design`. This is
the bridge between the core `aos-diagnose-lifecycle` diagnostic and the
ActiveCampaign-specific build work.

## Connector — activecampaign (graceful degradation)

Connector-gated on `activecampaign` (see `docs/connector-activecampaign.md`).

- **Connector present** → enumerate the live automations, their triggers and
  whether they are active; read engagement per automation.
- **Connector absent** → **degrade, do not fail.** Work from the `aos-activecampaign-connect`
  account map and `inbox/`; flag the gap.

## The lifecycle stages

The standard post-acquisition lifecycle, each stage needing its own automation:

| Stage | The automation that should exist |
|---|---|
| **Welcome / onboarding** | first impression; activation toward first value |
| **Nurture** | education for not-yet-ready contacts |
| **Conversion** | move a warm contact to a first purchase / deal |
| **Post-purchase** | onboarding the customer; setting up the next purchase |
| **Cross-sell / upsell** | expand the relationship |
| **Win-back / re-engagement** | recover lapsing contacts |
| **Churn-risk** | intervene before a customer leaves |
| **Advocacy / referral** | turn happy customers into a channel |

The exact stage model is tailored from `brand/` — a B2B deal cycle and a B2C
ecommerce cycle have different stages. The table is the starting frame.

## Process

### Step 0 — Preflight

1. Confirm the granted-folder root; read `AOS_CONFIG.md`.
2. Verify `client/CLIENT_CONFIG.md`. If absent → `aos-onboard`.
3. Read the `aos-activecampaign-connect` account map; read any core `aos-diagnose-lifecycle`
   deliverable for the strategic lifecycle read.
4. Scan `brand/` — define the lifecycle from how *this* client's customers buy.

### Step 1 — Build the coverage matrix

For each lifecycle stage, list the ActiveCampaign automations that work it (or
mark it uncovered). Note whether each automation is active and roughly how it
performs. Cross-reference the 7+1 layer band so the matrix slots into the AOS
framework.

### Step 2 — Find and rank the gaps

A gap is a stage with no automation, or one with a dead/underperforming
automation. Rank the gaps by value at risk — the churn-risk and win-back gaps
usually cost the most. Show the reasoning.

### Step 3 — Emit

Write `deliverables/<YYYY-MM>/activecampaign-lifecycle-map.md` — the matrix and
the ranked gap list, each gap mapped to an `aos-activecampaign-automation-design` brief.
Emit FNDs/RECs (dedup first). Present the draft — Accept / Revise / Regenerate.

## Output Sections

- Context + connector status
- The coverage matrix — stage × automation × active? × performance
- Ranked gaps — each with value-at-risk reasoning
- Hand-off briefs — one per gap, for `aos-activecampaign-automation-design`
- **What did we get wrong? What's missing?**

## Provenance

Every artifact carries the **standard provenance block** — `docs/artifact-versioning.md` §1.

## Hard Rules

1. **Map, don't build.** Produce the matrix and gap list; do not create
   automations — that is `aos-activecampaign-automation-design`.
2. **Degrade, never fail** when the connector is absent.
3. The lifecycle model is tailored from `brand/`, never a generic template.
4. **Privacy** — work with automation metadata and aggregate engagement.
5. Single client — operate only within the granted folder.

## Integration

- **Upstream:** `aos-activecampaign-connect`; core `aos-diagnose-lifecycle` (the strategic
  L5 read); `aos-activecampaign-audit`.
- **Downstream:** each gap becomes an `aos-activecampaign-automation-design` brief.

## Versioning

- **v0.1.0** — initial build. The stage model needs calibration across B2B / B2C
  / ecommerce clients.

**What did we get wrong? What's missing?**
