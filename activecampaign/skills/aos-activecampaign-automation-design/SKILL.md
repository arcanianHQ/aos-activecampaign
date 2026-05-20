---
name: aos-activecampaign-automation-design
description: Design an ActiveCampaign marketing automation from a GTM brief — the skill IS the prompt that commands ActiveCampaign's Active Intelligence automation-builder agent. Specifies triggers, conditions, waits, goals, and actions, governed by AOS brand intelligence. Trigger on "design an ActiveCampaign automation", "build a welcome series", "create a win-back automation".
scope: int-company
flavor: [company, advanced, internal]
class: content
domain: automation
layer: [L5]
client-scope: single-client
version: 0.1.0
owner: arcanian
allowed-tools: [Read, Grep, Glob, Bash, Write]
overlay: true
overlay-product: activecampaign
overlay-mode: add
requires-core: ">=0.40.0"
args-hint: "<automation purpose> — e.g. 'welcome series', 'win-back', or a gap brief from aos-activecampaign-lifecycle-map"
inputs:
  - AOS_CONFIG.md
  - client/CLIENT_CONFIG.md
  - brand/ (ICP, OFFER, POSITIONING — the automation must serve the strategy)
  - content-system/ (voice, patterns — for the emails inside the automation)
  - deliverables/<YYYY-MM>/activecampaign-lifecycle-map.md (the gap brief)
  - deliverables/<YYYY-MM>/activecampaign-taxonomy.md (the tag vocabulary)
  - activecampaign MCP tools (when the connector is present)
outputs:
  - deliverables/<YYYY-MM>/automations/<name>-design.md (the automation spec + the agent prompt)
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
tags: [activecampaign, automation, active-intelligence, design, L5]
---

## Data access

This skill's data lives in the **granted folder** — one client's folder, the working directory. Resolve zones per `docs/data-access-router.md` and `AOS_CONFIG.md`. Never hard-code paths. Client identity from `client/CLIENT_CONFIG.md` and `AOS_CONFIG.md`.

## Language

Resolve `communication-language` and `content-language` from `AOS_CONFIG.md` (per `docs/language-context.md`). Talk in `communication-language`; write the automation and its emails in `content-language`.

## Purpose

Design a complete ActiveCampaign automation from a GTM brief — and produce the
**precise prompt** that drives ActiveCampaign's **Active Intelligence
automation-builder agent** to build it.

This is the overlay's core idea. ActiveCampaign's automation-builder agent will
build an automation from a prompt; left to a generic prompt it produces a
generic automation. This skill instead composes the client's `brand/`
intelligence — ICP, offer, positioning — and the AOS lifecycle doctrine into a
**specification**, then issues that specification as the agent's instruction.
The skill is the prompt; Active Intelligence is the builder.

## Connector — activecampaign (graceful degradation)

Connector-gated on `activecampaign` (see `docs/connector-activecampaign.md`).

- **Connector present** → the agent prompt can be issued directly to the
  Active Intelligence automation-builder via the MCP tools; existing tags,
  lists, and goals are read so the automation references real objects.
- **Connector absent** → **degrade, do not fail.** Produce the full design and
  the agent prompt as a deliverable the operator pastes into ActiveCampaign once
  connected. Flag the gap. The design work does not require the connector.

## The automation spec

Every designed automation specifies, in AOS structure:

- **Goal** — the business outcome, stated so it maps to an ActiveCampaign
  automation goal (the Active Intelligence goal-from-prompt input).
- **Entry trigger** — what adds a contact (tag, list, event, segment, date).
- **Exit / goal conditions** — what completes or removes a contact.
- **Steps** — the ordered actions: emails, waits, conditional branches, tag
  changes, score changes, CRM actions, notifications.
- **Timing** — wait durations; where predictive sending applies.
- **Content** — for each email, a brief composed from `content-system/` voice
  and patterns (drafted in full by `aos-activecampaign-campaign-draft`).
- **Tag vocabulary** — every tag referenced exists in the `aos-activecampaign-taxonomy`
  scheme; no new free-form tags.

## Process

### Step 0 — Preflight

1. Confirm the granted-folder root; read `AOS_CONFIG.md`.
2. Verify `client/CLIENT_CONFIG.md`. If absent → `aos-onboard`.
3. Read the `aos-activecampaign-connect` account map, the `aos-activecampaign-taxonomy` scheme, and the
   `aos-activecampaign-lifecycle-map` gap brief if this design answers a gap.
4. Scan `brand/` and `content-system/`.

### Step 1 — Design the automation

Work the automation spec above end to end. Show the flow as a clear step list or
diagram. Tie every step to the goal; cut steps that do not serve it.

### Step 2 — Compose the agent prompt

Translate the design into the **Active Intelligence automation-builder prompt** —
a precise, unambiguous instruction the agent can build from: the goal, the
trigger, every step, every condition, every wait, in plain language the agent
parses. This prompt is part of the deliverable, quoted verbatim.

### Step 3 — Emit

Write `deliverables/<YYYY-MM>/automations/<name>-design.md` — the design and the
agent prompt. Emit a `REC`. Present the draft — Accept / Revise / Regenerate.
**Building the automation in the live account is a separate, confirmed step.**

## Output Sections

- Context + connector status
- The automation design — goal, trigger, steps, timing, exits
- The Active Intelligence automation-builder prompt (verbatim)
- Email briefs — one per email, for `aos-activecampaign-campaign-draft`
- **What did we get wrong? What's missing?**

## Provenance

Every artifact carries the **standard provenance block** — `docs/artifact-versioning.md` §1.

## Hard Rules

1. **Design + prompt, then confirm.** Produce the design and the agent prompt.
   Building it live in ActiveCampaign is a separate, explicitly confirmed step.
2. **Drive the agent, don't replace it.** The deliverable is a precise prompt for
   the Active Intelligence automation-builder — composed from `brand/`, not generic.
3. **Use the governed taxonomy** — every tag referenced exists in the
   `aos-activecampaign-taxonomy` scheme; never invent free-form tags.
4. **Degrade, never fail** when the connector is absent.
5. Every step serves the goal — cut the rest.
6. Single client — operate only within the granted folder.

## Integration

- **Upstream:** `aos-activecampaign-lifecycle-map` (the gap brief); `aos-activecampaign-taxonomy` (the
  vocabulary); `aos-activecampaign-connect`.
- **Downstream:** `aos-activecampaign-campaign-draft` drafts each email; `aos-activecampaign-performance`
  reviews the automation once live.

## Versioning

- **v0.1.0** — initial build. The agent-prompt format will be refined as the
  Active Intelligence automation-builder evolves.

**What did we get wrong? What's missing?**
