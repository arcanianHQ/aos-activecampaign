---
name: aos-activecampaign-calibrate
description: Calibration loop for ActiveCampaign content — learns from the edits an operator makes to aos-activecampaign-campaign-draft output and records the patterns so future drafts need fewer corrections. Trigger on "calibrate ActiveCampaign drafts", "the ActiveCampaign emails keep needing the same fixes", "learn from my edits".
scope: int-company
flavor: [company, advanced, internal]
class: intelligence
domain: calibration
layer: [L6]
client-scope: single-client
version: 0.1.0
owner: arcanian
allowed-tools: [Read, Grep, Glob, Bash, Write]
overlay: true
overlay-product: activecampaign
overlay-mode: add
requires-core: ">=0.40.0"
args-hint: "(no args — compares recent aos-activecampaign-campaign-draft output against the operator's edited / sent versions)"
inputs:
  - AOS_CONFIG.md
  - client/CLIENT_CONFIG.md
  - content/<YYYY-MM>/activecampaign/ (the drafts)
  - inbox/**/*.md (operator-edited or as-sent versions, when supplied)
  - ontology/calibration/ (prior calibration records — append, do not overwrite)
  - activecampaign MCP tools (when the connector is present — to read as-sent campaigns)
outputs:
  - ontology/calibration/CAL-NNN-activecampaign-*.md (the calibration records)
preflight:
  - client-config
connector:
  name: activecampaign
  required: false
  degrades: true
ontology:
  consumes: [Layer]
  emits: [CAL]
privacy:
  enumerates-accounts: false
  cross-client-reads: false
safety:
  mode: mutates-state
  requires_confirmation: true
tags: [activecampaign, calibration, content, feedback-loop, L6]
---

## Data access

This skill's data lives in the **granted folder** — one client's folder, the working directory. Resolve zones per `docs/data-access-router.md` and `AOS_CONFIG.md`. Never hard-code paths. Client identity from `client/CLIENT_CONFIG.md` and `AOS_CONFIG.md`.

## Language

Resolve `communication-language` and `content-language` from `AOS_CONFIG.md` (per `docs/language-context.md`). Talk in `communication-language`.

## Purpose

Close the loop on ActiveCampaign content quality. `aos-activecampaign-campaign-draft`
produces drafts; the operator edits them before sending. Those edits are signal —
they say where the draft was consistently wrong. This skill **compares the draft
against the edited / as-sent version**, extracts the recurring corrections, and
records them so `aos-activecampaign-campaign-draft` applies them next time and the operator
stops making the same fix.

It is the ActiveCampaign analogue of the core Cowork calibration loop. Over
time, the calibration records also become the input for ActiveCampaign's
brand-voice personalization (Spring 2026) — a tuned, account-specific voice.

## Connector — activecampaign (graceful degradation)

Connector-gated on `activecampaign` (see `docs/connector-activecampaign.md`).

- **Connector present** → read the **as-sent** campaign content from
  ActiveCampaign and diff it against the matching draft in `content/`.
- **Connector absent** → **degrade, do not fail.** Use operator-edited versions
  the user placed in `inbox/`; flag the gap. With neither, ask the operator to
  supply the edited versions — calibration needs the after, not just the before.

## Process

### Step 0 — Preflight

1. Confirm the granted-folder root; read `AOS_CONFIG.md`.
2. Verify `client/CLIENT_CONFIG.md`. If absent → `aos-onboard`.
3. Read prior `ontology/calibration/CAL-*-activecampaign-*` records — calibration
   is cumulative; this run **appends**.

### Step 1 — Pair drafts with their edited versions

For each recent `aos-activecampaign-campaign-draft` output, find the operator-edited or
as-sent version (live via the connector, or from `inbox/`). Pairs with no
"after" are skipped — note them.

### Step 2 — Extract the recurring corrections

Diff each pair. Classify edits — voice/tone, structure, subject-line style, CTA
phrasing, personalization, length. A correction counts as a **pattern** only if
it recurs across pairs; a one-off edit is noise. Show the evidence — the
specific before/after — for each pattern.

### Step 3 — Record the calibration

Write each pattern as a `CAL` record to `ontology/calibration/`: what the draft
did, what the operator changed it to, the rule for next time. Present the
records — Accept / Revise / Regenerate. `aos-activecampaign-campaign-draft` reads these on
its next run.

## Output Sections

- Pairs compared — drafts vs edited/as-sent (and pairs skipped for no "after")
- Recurring corrections — each with before/after evidence and a rule
- Calibration records emitted
- **What did we get wrong? What's missing?**

## Provenance

Every artifact carries the **standard provenance block** — `docs/artifact-versioning.md` §1.

## Hard Rules

1. **A pattern recurs; a one-off is noise.** Only record corrections seen across
   multiple pairs. Show the evidence.
2. **Append, never overwrite.** Calibration is cumulative — add `CAL` records;
   supersede an old one explicitly, never silently.
3. **Degrade, never fail** when the connector is absent — use `inbox/` versions
   or ask the operator for the edited versions.
4. Calibration needs the "after" — never infer corrections from a draft alone.
5. Single client — operate only within the granted folder.

## Integration

- **Upstream:** `aos-activecampaign-campaign-draft` (the drafts being calibrated).
- **Downstream:** `aos-activecampaign-campaign-draft` reads the `CAL` records; the records
  also feed ActiveCampaign brand-voice personalization once that is available.

## Versioning

- **v0.1.0** — initial build. The edit-classification taxonomy needs refinement
  after real calibration cycles.

**What did we get wrong? What's missing?**
