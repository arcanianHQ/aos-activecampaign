---
name: aos-activecampaign-taxonomy
description: Design and enforce a disciplined ActiveCampaign tag, custom-field, and list taxonomy — the cure for the tag-sprawl that makes most ActiveCampaign accounts unworkable. Produces a governed taxonomy spec and a migration plan. Trigger on "fix my ActiveCampaign tags", "tag taxonomy", "clean up ActiveCampaign", "organize my custom fields".
scope: int-company
flavor: [company, advanced, internal]
class: intelligence
domain: governance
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
  - brand/ (ICP, OFFER — the taxonomy must serve real segments)
  - deliverables/<YYYY-MM>/activecampaign-account-map.md
  - deliverables/<YYYY-MM>/activecampaign-audit.md (if present — the sprawl finding)
  - ontology/recommendations/ (taxonomy RECs from aos-activecampaign-audit)
  - activecampaign MCP tools (when the connector is present)
outputs:
  - deliverables/<YYYY-MM>/activecampaign-taxonomy.md (the governed taxonomy spec + migration plan)
  - ontology/recommendations/REC-NNN-*.md
preflight:
  - client-config
  - aos-activecampaign-connect
connector:
  name: activecampaign
  required: false
  degrades: true
ontology:
  consumes: [FND, REC, Layer]
  emits: [REC]
privacy:
  enumerates-accounts: false
  cross-client-reads: false
safety:
  mode: mutates-state
  requires_confirmation: true
tags: [activecampaign, taxonomy, tags, custom-fields, governance, L5]
---

## Data access

This skill's data lives in the **granted folder** — one client's folder, the working directory. Resolve zones per `docs/data-access-router.md` and `AOS_CONFIG.md`. Never hard-code paths. Client identity from `client/CLIENT_CONFIG.md` and `AOS_CONFIG.md`.

## Language

Resolve `communication-language` and `content-language` from `AOS_CONFIG.md` (per `docs/language-context.md`). Talk in `communication-language`; write client-facing artifacts in `content-language`.

## Purpose

Tag sprawl is ActiveCampaign's most common failure mode — hundreds of free-form
tags, no convention, duplicates, dead tags, no one able to segment reliably.
This skill designs a **governed taxonomy**: a disciplined naming scheme for
tags, custom fields, and lists that serves the client's actual segments, plus a
**migration plan** from the current mess to the target.

It produces a **spec** — the design and the plan. By default it does not mutate
the account; applying the migration is a confirmed, deliberate step (see Hard
Rules). The taxonomy is the substrate every other `aos-activecampaign-*` skill relies on.

## Connector — activecampaign (graceful degradation)

Connector-gated on `activecampaign` (see `docs/connector-activecampaign.md`).

- **Connector present** → read the live tag / field / list inventory; identify
  duplicates, dead tags, and convention breaks.
- **Connector absent** → **degrade, do not fail.** Work from the `aos-activecampaign-connect`
  account map and `inbox/` exports; flag the gap; the migration plan is then a
  template to apply once connected.

## The taxonomy model

A disciplined ActiveCampaign taxonomy separates tags by **purpose**, with a
prefix convention so any tag's role is obvious:

| Prefix family | Purpose | Example |
|---|---|---|
| `source:` | how the contact entered | `source:webinar-q2` |
| `stage:` | lifecycle stage | `stage:onboarding` |
| `behaviour:` | what the contact did | `behaviour:clicked-pricing` |
| `segment:` | ICP / audience membership | `segment:enterprise` |
| `interest:` | topic / product interest | `interest:automation` |
| `status:` | operational state | `status:suppressed` |

Custom fields hold **structured** attributes (values that need to be queried or
displayed); tags hold **membership** facts. Lists hold the **consent boundary** —
never used as ad-hoc segments. The exact families are tailored per client from
`brand/`; the table above is the starting convention.

## Process

### Step 0 — Preflight

1. Confirm the granted-folder root; read `AOS_CONFIG.md`.
2. Verify `client/CLIENT_CONFIG.md`. If absent → `aos-onboard`.
3. Read the `aos-activecampaign-connect` account map and any `aos-activecampaign-audit` taxonomy finding.
4. Scan `brand/` — the taxonomy must serve *this ICP's* real segments.

### Step 1 — Diagnose the current state

Inventory the existing tags / fields / lists. Cluster them, find duplicates,
dead tags (no contacts, or no automation reference), and convention breaks.
Show the count: "X tags → Y after consolidation."

### Step 2 — Design the target taxonomy

Tailor the prefix-family model to the client. Define each family, the naming
rule, and the rule for tag vs custom field vs list. Map every kept tag to its
new name; mark every tag to retire.

### Step 3 — Migration plan

Write the ordered migration: which tags to merge, rename, retire; which custom
fields to add or consolidate; the sequence so no automation breaks mid-migration.
Flag every automation that references a tag being changed.

### Step 4 — Emit

Write `deliverables/<YYYY-MM>/activecampaign-taxonomy.md` — the target taxonomy
and the migration plan. Emit a `REC` per significant change. Present the draft —
Accept / Revise / Regenerate.

## Output Sections

- Context + connector status
- Current state — the sprawl, with counts
- Target taxonomy — families, naming rules, tag-vs-field-vs-list rule
- Migration plan — ordered, with automation-impact flags
- **What did we get wrong? What's missing?**

## Provenance

Every artifact carries the **standard provenance block** — `docs/artifact-versioning.md` §1.

## Hard Rules

1. **Spec, then confirm.** Produce the taxonomy spec and migration plan. Mutating
   the live account (renaming/merging/retiring tags) is a separate, explicitly
   confirmed step — never run silently as part of design.
2. **Never break an automation.** Flag every automation referencing a changing
   tag; sequence the migration so no automation loses its trigger mid-way.
3. **Degrade, never fail** when the connector is absent.
4. The taxonomy serves *this client's* segments — not a generic template.
5. **Privacy** — work with tag/field metadata and counts, never contact records.
6. Single client — operate only within the granted folder.

## Integration

- **Upstream:** `aos-activecampaign-audit` (the sprawl finding); `aos-activecampaign-connect`.
- **Downstream:** `aos-activecampaign-segment-build` and `aos-activecampaign-automation-design` consume
  the governed taxonomy as their vocabulary.

## Versioning

- **v0.1.0** — initial build. The prefix-family model needs calibration after
  real account migrations.

**What did we get wrong? What's missing?**
