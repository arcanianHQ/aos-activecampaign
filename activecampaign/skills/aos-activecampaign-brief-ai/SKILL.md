---
name: aos-activecampaign-brief-ai
description: Author a paste-ready brief for ActiveCampaign's Active Intelligence — the precise, schema-strict prompt that the AI agent (automation builder, segment builder, form generator, goal-from-prompt) reads verbatim and builds from. Emits one canonical Markdown block the operator copies into the AC AI chat. Trigger on "brief Active Intelligence", "write the AI brief", "make a paste-ready AC AI prompt", "build a dealer-notification automation brief".
scope: int-company
flavor: [company, advanced, internal]
class: content
domain: ai-brief
layer: [L5, L6]
client-scope: single-client
version: 0.1.0
owner: arcanian
allowed-tools: [Read, Grep, Glob, Bash, Write]
overlay: true
overlay-product: activecampaign
overlay-mode: add
requires-core: ">=0.40.0"
args-hint: "<what to build> — e.g. 'dealer notification automation', a pointer to an aos-activecampaign-automation-design output, a segment intent. Optional: --agent automation|segment|form|goal (defaults: inferred)."
inputs:
  - AOS_CONFIG.md
  - client/CLIENT_CONFIG.md
  - brand/ (ICP, OFFER, POSITIONING — when the brief needs voice or audience)
  - content-system/ (voice + patterns for email bodies)
  - deliverables/<YYYY-MM>/activecampaign-account-map.md (custom-field IDs + tag IDs — MUST come from here)
  - deliverables/<YYYY-MM>/automations/<name>-design.md (when briefing an automation already designed)
  - deliverables/<YYYY-MM>/activecampaign-segments.md (when briefing a segment)
  - deliverables/<YYYY-MM>/ai-briefs/ (prior briefs for the same target — iterate, do not rewrite blind)
  - activecampaign MCP tools (when the connector is present — verify field/tag IDs against the live account)
outputs:
  - deliverables/<YYYY-MM>/ai-briefs/<name>-v<N>.md (the paste-ready brief in a fenced block)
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
tags: [activecampaign, active-intelligence, ai-brief, automation, segment, prompt, L5, L6]
---

## Data access

This skill's data lives in the **granted folder** — one client's folder, the working directory. Resolve zones per `docs/data-access-router.md` and `AOS_CONFIG.md`. Never hard-code paths. Client identity from `client/CLIENT_CONFIG.md` and `AOS_CONFIG.md`.

## Language

Resolve `communication-language` and `content-language` from `AOS_CONFIG.md` (per `docs/language-context.md`). Talk to the user in `communication-language`. **Email bodies and subjects inside the brief are written in their target locale** — German body in `de-DE`, French in `fr-FR`, Dutch in `nl-NL`, etc. — not in `content-language` blindly. The brief is multi-locale by design.

## Purpose

Produce a **paste-ready brief** for ActiveCampaign's Active Intelligence — the
precise, schema-strict prompt that an AC AI agent (automation builder, segment
builder, form generator, goal-from-prompt) reads *verbatim* and builds from.
A generic prompt produces a generic build. This skill produces a brief that
specifies every field, every branch, every constraint, in the exact shape AC's
AI expects.

It is the operational endpoint of the overlay. Other skills *design* (what to
build, why, mapped to lifecycle); this skill *briefs* (the exact prompt to
paste). When `aos-activecampaign-automation-design` finishes its design step,
its agent-prompt section is authored by this skill's template.

## Connector — activecampaign (graceful degradation)

Connector-gated on `activecampaign` (see `docs/connector-activecampaign.md`).

- **Connector present** → verify custom-field IDs and tag IDs against the live
  account before they go in the brief; flag any ID that does not exist.
- **Connector absent** → **degrade, do not fail.** Read IDs from the
  `aos-activecampaign-connect` account map. Where an ID is unknown, write
  `<custom field id: TBD — verify in AC>` in the brief and list it in the gap
  callout — never invent an ID.

## The four brief templates

The skill chooses a template by **target agent** — passed via `--agent` or
inferred from the intent.

### Template A — Automation builder

```text
Build me [a/an] <thing>. Specs below — implement exactly as described.

Name: <name>

Trigger:
- Type: "<Contact field changes | Tag added | Form submitted | Date-based | …>"
- Field/event: <field name (custom field id N)> | <tag name (id N)> | <event>
- Condition: <changes to any value | equals X | …>
- Runs: <Once per contact | Multiple times per contact (re-fires on …)>
- Segment: <Any list | a named segment>

Workflow logic in order:

1. <step>
2. If/Else — <branch name>:
   - Condition: <contact has tag X (id N) | field Y equals Z>
   - TRUE branch: <action>
   - FALSE branch: continue to step <N>
3. If/Else — <branch name> (nested where required):
   - Branch <label>: <condition> → go to step <N>
   - Branch <label>: <condition> → go to step <N>
   - Else: End This Automation
N. Send <Notification|Marketing> Email — <variant label>:
   - From name: <…>
   - From email: <…>
   - To: <%RECIPIENT% or a literal address>
   - CC: <…>
   - Reply-To: <…>
   - Subject: <subject in the variant's locale, with %FIELDNAME% personalization>
   - Body (plain text|HTML):
<verbatim body block in the variant's locale>

Important constraints:
- All %FIELDNAME% are AC personalization tags — leave them exactly as shown;
  AC resolves them at send time from the contact record.
- <Plain text | HTML> for all emails in this automation.
- <Do-NOT list — e.g. do NOT add to a list / do NOT change tags / no waits>
- After sending, the automation simply ends — no further actions, no goals.

After build: present the workflow visualization but do not activate the
automation until I review and confirm.
```

### Template B — Segment builder

```text
Build me a segment. Spec below — build exactly as described.

Name: <segment name>
Purpose: <what this segment is used for, in one line>

Inclusion rules (ALL must be true unless noted):
- <field/tag/behaviour condition> — <reason>
- …

Exclusion rules (ANY excludes):
- <condition> — <reason>
- …

Tag / field vocabulary used:
- <tag/field name (id N)> — <one-line meaning>
- …

After build: show the count and the first 20 sample contacts; do not use the
segment in a send until I review and confirm.
```

### Template C — Form generator

```text
Build me a form. Spec below — build exactly as described.

Name: <form name>
Goal: <what conversion this form drives, in one line>

Fields (in order):
- <Field label> — <type> — <required? | optional> — <maps to: contact field / custom field id N>
- …

On submit:
- Add to list: <list name (id N)> | none
- Add tags: <tag (id N), tag (id N)> | none
- Trigger automation: <name> | none
- Redirect to: <URL> | thank-you on page

Style: <plain | branded — point to brand/ if branded>

After build: render a preview; do not embed on the site until I review and confirm.
```

### Template D — Goal-from-prompt

```text
Set me a goal. Spec below — set exactly as described.

Goal name: <name>
Business outcome (plain language): <what real-world result this represents>

Goal definition:
- Trigger: <contact reaches stage X | field Y equals Z | tag added | URL visited>
- Counts: <once per contact | every match>

Where this goal is used:
- Automation: <name> — as goal | as exit condition
- Reporting: <yes/no>

After set: confirm the definition; do not attach to automations until I review.
```

## Process

### Step 0 — Preflight

1. Confirm the granted-folder root; read `AOS_CONFIG.md`.
2. Verify `client/CLIENT_CONFIG.md`. If absent → `aos-onboard`.
3. Read the `aos-activecampaign-connect` account map — every custom-field ID and
   tag ID referenced in the brief comes from here (or, if the connector is live,
   is verified against it). **Never invent an ID.**
4. Resolve the target agent: explicit `--agent`, else infer from the intent
   (a trigger + workflow → automation; an audience spec → segment; a form goal
   → form; a single outcome → goal).
5. Check `deliverables/<YYYY-MM>/ai-briefs/` for a prior brief on the same
   target. If one exists, **iterate** — read it, apply the requested change
   (e.g. "add NL/BE"), and emit a new version `<name>-v<N+1>.md`.

### Step 1 — Author the brief

Pick the matching template (A/B/C/D). Fill every section. Rules:

- **Schema strictness.** Use the literal field labels (From name, From email,
  To, CC, Reply-To, Subject, Body). Don't paraphrase the schema — AC's AI
  parses these labels.
- **IDs are real.** Every `(id N)` reference comes from the account map.
- **Personalization tags verbatim.** `%FIRSTNAME%`, `%EMAIL%`, custom-field
  tags like `%DEALER_EMAIL_LIST%` — leave exactly as the account map shows them.
- **Locale-correct bodies.** Email bodies and subjects are written in the
  variant's locale (German body for a DE branch, etc.), not in
  `content-language`. Use any prior `aos-localize-*` calibration when relevant.
- **Numbered, ordered workflow.** Branches inside the numbering, with explicit
  branch labels and TRUE/FALSE / Branch X arrows pointing to step numbers.
- **Explicit constraints.** State plain text vs HTML; state what NOT to do
  (no list-add, no tag changes, no further steps); state the deactivation hold.

### Step 2 — Emit the brief

Write `deliverables/<YYYY-MM>/ai-briefs/<name>-v<N>.md`. The file has two parts:

1. A short header — what this brief is, target agent, source design pointer,
   prior-version pointer (if iterating), unresolved IDs (the gap callout).
2. The **brief itself in a fenced ```text block** — exactly the content the
   operator pastes into the AC AI chat. The fenced block is the deliverable;
   the header is metadata.

Present the draft — Accept / Revise / Regenerate. The operator copies the
fenced block.

### Step 3 — After the user pastes (out of scope but documented)

This skill stops at "brief authored". The operator pastes; AC's AI builds;
the operator reviews; the operator activates. The deactivation hold in every
template makes that review explicit. The follow-up review/test plan lives
in `aos-activecampaign-automation-design` (for automations) and
`aos-activecampaign-performance` (post-activation).

## Output Sections

- Header — target agent, source design, prior version (if any), unresolved IDs
- The brief (fenced ```text block, paste-ready)
- **What did we get wrong? What's missing?**

## Provenance

Every artifact carries the **standard provenance block** — `docs/artifact-versioning.md` §1.

## Hard Rules

1. **The brief is paste-ready.** The fenced block is what the operator pastes
   into AC's Active Intelligence — no further editing required. If a value is
   genuinely unknown (a custom-field ID, a tag), write `<… : TBD — verify in AC>`
   and list it in the gap callout — never invent.
2. **Schema strictness.** Use the canonical labels and structure of the chosen
   template; don't reword them.
3. **Personalization tags verbatim** — never reword `%FIELDNAME%`.
4. **Locale-correct bodies** — write each variant in its locale, not in
   `content-language` blindly.
5. **Always end with the deactivation hold** — "present the visualization /
   show the count / render the preview; do not activate / send / embed until
   I review and confirm."
6. **Iterate, never rewrite blind.** When a prior brief exists for the same
   target, read it, apply the diff, emit `-v<N+1>`. Old versions stay.
7. **Degrade, never fail** when the connector is absent.
8. Single client — operate only within the granted folder.

## Integration

- **Upstream:** `aos-activecampaign-automation-design` (the design feeds the
  Template A brief); `aos-activecampaign-segment-build` (feeds Template B);
  `aos-activecampaign-pipeline` (feeds Template A briefs for task automations);
  `aos-activecampaign-connect` (the account map of IDs).
- **Downstream:** operator pastes the brief into AC's Active Intelligence; the
  AC AI builds; review; activate. `aos-activecampaign-performance` reviews the
  result once live; `aos-activecampaign-calibrate` learns from any edits the
  operator made *after* the AC AI built.

## Versioning

- **v0.1.0** — initial build. Templates A–D modelled on the Wellis dealer-
  notification brief (DE/FR/NL multi-language automation, 2026-05-20). Template
  C (form) and Template D (goal) will firm up after real runs; the Wellis
  example is the calibration source for Template A.

**What did we get wrong? What's missing?**
