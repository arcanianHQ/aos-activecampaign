---
name: aos-activecampaign-campaign-draft
description: Draft an ActiveCampaign campaign or automation email in the client's brand voice, structured for ActiveCampaign and ready to push via the connector. Wraps the core aos-draft-content after-step. Trigger on "draft an ActiveCampaign email", "write a campaign for ActiveCampaign", "draft the welcome email".
scope: int-company
flavor: [company, advanced, internal]
class: content
domain: content
layer: [L6, L7]
client-scope: single-client
version: 0.1.0
owner: arcanian
allowed-tools: [Read, Grep, Glob, Bash, Write]
overlay: true
overlay-product: activecampaign
overlay-mode: wrap
wraps: aos-draft-content
wrap-point: after
requires-core: ">=0.40.0"
args-hint: "<what to draft> — a campaign topic, or an email brief from aos-activecampaign-automation-design"
inputs:
  - AOS_CONFIG.md
  - client/CLIENT_CONFIG.md
  - brand/ (ICP, OFFER, POSITIONING)
  - content-system/ (voice, patterns, content-type specs)
  - deliverables/<YYYY-MM>/automations/<name>-design.md (email briefs, if drafting for an automation)
  - ontology/calibration/ (prior aos-activecampaign-calibrate learnings)
  - activecampaign MCP tools (when the connector is present)
outputs:
  - content/<YYYY-MM>/activecampaign/<name>.md (the draft, AC-structured)
preflight:
  - client-config
connector:
  name: activecampaign
  required: false
  degrades: true
ontology:
  consumes: [REC, Layer, Goal]
  emits: []
privacy:
  enumerates-accounts: false
  cross-client-reads: false
safety:
  mode: mutates-state
  requires_confirmation: true
tags: [activecampaign, content, email, campaign, draft, L6, L7]
---

## Data access

This skill's data lives in the **granted folder** — one client's folder, the working directory. Resolve zones per `docs/data-access-router.md` and `AOS_CONFIG.md`. Never hard-code paths. Client identity from `client/CLIENT_CONFIG.md` and `AOS_CONFIG.md`.

## Language

Resolve `communication-language` and `content-language` from `AOS_CONFIG.md` (per `docs/language-context.md`). Talk in `communication-language`; write the email in `content-language`.

## Purpose

Draft an ActiveCampaign email — a broadcast campaign or a step inside an
automation — in the client's brand voice, **structured for ActiveCampaign** and
ready to push through the connector.

This skill is an **overlay wrap** of the core `aos-draft-content` skill,
`wrap-point: after`: core drafting runs as it always does — composing `brand/`
and `content-system/` into a voiced draft — and this skill runs **after** to add
the ActiveCampaign-specific layer that core has no reason to know about.

## What the wrap adds (after `aos-draft-content`)

- **AC email structure** — subject line + preview text as distinct fields;
  body in the block structure ActiveCampaign's editor expects; a clear CTA.
- **Personalization tags** — ActiveCampaign merge/personalization fields placed
  where the draft addresses the contact, ready for the email-personalization
  agent.
- **Predictive-sending note** — flag where predictive send time should apply.
- **Segment / audience binding** — name the `aos-activecampaign-segment-build` segment this
  email targets.
- **Automation context** — when drafting an automation step, honour the brief
  from `aos-activecampaign-automation-design` (position in the flow, the goal, the prior step).
- **Calibration** — apply prior `aos-activecampaign-calibrate` learnings before presenting.

## Connector — activecampaign (graceful degradation)

Connector-gated on `activecampaign` (see `docs/connector-activecampaign.md`).

- **Connector present** → after the draft is confirmed, it can be pushed to
  ActiveCampaign as a campaign or template via the MCP tools.
- **Connector absent** → **degrade, do not fail.** Produce the draft as a
  granted-folder deliverable the operator pastes into ActiveCampaign; flag the gap.

## Process

### Step 0 — Core draft

Core `aos-draft-content` produces the voiced draft from `brand/` +
`content-system/`. This wrap runs after it.

### Step 1 — Restructure for ActiveCampaign

Recast the draft into AC email structure: subject, preview text, block body, CTA.
Place personalization tags. Bind the target segment. If this is an automation
step, align it to the `aos-activecampaign-automation-design` brief.

### Step 2 — Apply calibration

Apply any prior `aos-activecampaign-calibrate` learnings — the patterns the operator has
repeatedly corrected.

### Step 3 — Emit

Write the draft to `content/<YYYY-MM>/activecampaign/<name>.md`. Present it —
Accept / Revise / Regenerate. **Pushing it live to ActiveCampaign is a separate,
confirmed step.**

## Output Sections

- The email — subject, preview text, body, CTA
- Personalization tags placed
- Target segment + (if applicable) automation-step context
- Connector status — pushable now, or a deliverable to paste
- **What did we get wrong? What's missing?**

## Provenance

Every artifact carries the **standard provenance block** — `docs/artifact-versioning.md` §1.

## Hard Rules

1. **Wrap, don't replace.** Core `aos-draft-content` owns the voice and the
   brand composition; this skill only adds the ActiveCampaign layer after it.
2. **Draft, then confirm the push.** Writing the draft to the granted folder is
   normal; pushing it live to ActiveCampaign is a separate, explicitly confirmed step.
3. **Degrade, never fail** when the connector is absent.
4. Apply `aos-activecampaign-calibrate` learnings before presenting.
5. Single client — operate only within the granted folder.
6. Write drafts to `content/`, never to `brand/`.

## Integration

- **Wraps:** `aos-draft-content` (`wrap-point: after`).
- **Upstream:** `aos-activecampaign-automation-design` (email briefs); `aos-activecampaign-segment-build`
  (the target segment).
- **Downstream:** `aos-activecampaign-calibrate` learns from edits made to these drafts;
  `aos-activecampaign-performance` reviews them once sent.

## Versioning

- **v0.1.0** — initial build. The AC email-structure mapping needs refinement
  after real pushes through the connector.

**What did we get wrong? What's missing?**
