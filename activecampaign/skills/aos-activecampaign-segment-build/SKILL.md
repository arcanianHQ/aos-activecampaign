---
name: aos-activecampaign-segment-build
description: Turn the client's ICP and brand intelligence into ActiveCampaign segments — and produce the precise prompt that drives ActiveCampaign's Active Intelligence segment-builder agent. Trigger on "build ActiveCampaign segments", "segment my list", "turn my ICP into segments", "who should I target in ActiveCampaign".
scope: int-company
flavor: [company, advanced, internal]
class: content
domain: segmentation
layer: [L5]
client-scope: single-client
version: 0.1.0
owner: arcanian
allowed-tools: [Read, Grep, Glob, Bash, Write]
overlay: true
overlay-product: activecampaign
overlay-mode: add
requires-core: ">=0.40.0"
args-hint: "(no args, or a segment focus — e.g. 'enterprise', 'high-intent')"
inputs:
  - AOS_CONFIG.md
  - client/CLIENT_CONFIG.md
  - brand/ (ICP — the primary input; OFFER, POSITIONING)
  - deliverables/<YYYY-MM>/activecampaign-account-map.md
  - deliverables/<YYYY-MM>/activecampaign-taxonomy.md (the tag / field vocabulary)
  - activecampaign MCP tools (when the connector is present)
outputs:
  - deliverables/<YYYY-MM>/activecampaign-segments.md (the segment specs + the agent prompts)
  - ontology/recommendations/REC-NNN-*.md
preflight:
  - client-config
  - aos-activecampaign-connect
connector:
  name: activecampaign
  required: false
  degrades: true
ontology:
  consumes: [REC, Layer, Goal]
  emits: [REC]
privacy:
  enumerates-accounts: false
  cross-client-reads: false
safety:
  mode: mutates-state
  requires_confirmation: true
tags: [activecampaign, segments, icp, active-intelligence, L5]
---

## Data access

This skill's data lives in the **granted folder** — one client's folder, the working directory. Resolve zones per `docs/data-access-router.md` and `AOS_CONFIG.md`. Never hard-code paths. Client identity from `client/CLIENT_CONFIG.md` and `AOS_CONFIG.md`.

## Language

Resolve `communication-language` and `content-language` from `AOS_CONFIG.md` (per `docs/language-context.md`). Talk in `communication-language`; write client-facing artifacts in `content-language`.

## Purpose

Turn the client's **ICP** — the AOS brand-intelligence artifact — into a set of
working ActiveCampaign **segments**, and produce the **precise prompt** that
drives ActiveCampaign's **Active Intelligence segment-builder agent** to create
each one.

ActiveCampaign's segment-builder agent builds a segment from a plain-language
description of the ideal customer. A vague description yields a vague segment.
This skill instead reads the ICP — the firmographics, behaviours, jobs-to-be-
done, buying signals AOS has already articulated — and turns each ICP facet into
a crisp segment definition the agent can build accurately.

## Connector — activecampaign (graceful degradation)

Connector-gated on `activecampaign` (see `docs/connector-activecampaign.md`).

- **Connector present** → read which tags, custom fields, and behaviours
  actually exist, so each segment definition references real, queryable data;
  the agent prompt can be issued via the MCP tools.
- **Connector absent** → **degrade, do not fail.** Produce the segment specs and
  agent prompts as a deliverable to apply once connected; flag the gap. Note
  which definitions depend on fields/tags that may not yet exist (a
  `aos-activecampaign-taxonomy` dependency).

## Process

### Step 0 — Preflight

1. Confirm the granted-folder root; read `AOS_CONFIG.md`.
2. Verify `client/CLIENT_CONFIG.md`. If absent → `aos-onboard`.
3. Read the `aos-activecampaign-connect` account map and the `aos-activecampaign-taxonomy` scheme.
4. Read `brand/` ICP thoroughly — it is the primary input.

### Step 1 — Derive segments from the ICP

For each meaningful ICP facet — a firmographic cut, a behaviour, a buying-stage,
a job-to-be-done — define a segment: its purpose, the contacts it should hold,
and the tag / field / behaviour conditions that compute it. Keep segments
**dynamic** (computed from conditions), never ad-hoc static lists. Map each to
the tag vocabulary from `aos-activecampaign-taxonomy`; flag any condition that needs a tag
or field that does not exist yet.

### Step 2 — Compose the agent prompts

For each segment, write the **Active Intelligence segment-builder prompt** — the
plain-language ideal-customer description, made precise: the firmographics, the
behaviours, the inclusion and exclusion rules, in the form the agent builds
from. Quote each prompt verbatim in the deliverable.

### Step 3 — Emit

Write `deliverables/<YYYY-MM>/activecampaign-segments.md` — the segment specs and
the agent prompts. Emit a `REC`. Present the draft — Accept / Revise / Regenerate.
**Creating segments in the live account is a separate, confirmed step.**

## Output Sections

- Context + connector status
- Segments — each with purpose, conditions, and the ICP facet it serves
- The Active Intelligence segment-builder prompts (verbatim)
- Taxonomy dependencies — fields/tags that must exist first
- **What did we get wrong? What's missing?**

## Provenance

Every artifact carries the **standard provenance block** — `docs/artifact-versioning.md` §1.

## Hard Rules

1. **Spec + prompt, then confirm.** Produce the segment specs and agent prompts.
   Creating segments live is a separate, explicitly confirmed step.
2. **Segments are dynamic** — computed from conditions, not static one-off lists.
3. **Use the governed taxonomy** — reference real tags/fields; flag missing ones
   as an `aos-activecampaign-taxonomy` dependency rather than inventing them.
4. **Drive the agent** — each prompt is composed from the ICP, not generic.
5. **Degrade, never fail** when the connector is absent.
6. **Privacy** — define segments by conditions; never enumerate or export the
   contacts inside them.
7. Single client — operate only within the granted folder.

## Integration

- **Upstream:** `aos-build-icp` / `brand/` (the ICP); `aos-activecampaign-taxonomy`;
  `aos-activecampaign-connect`.
- **Downstream:** `aos-activecampaign-automation-design` triggers on these segments;
  `aos-activecampaign-campaign-draft` targets them.

## Versioning

- **v0.1.0** — initial build. The agent-prompt format tracks the Active
  Intelligence segment-builder as it evolves.

**What did we get wrong? What's missing?**
