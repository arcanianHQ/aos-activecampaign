---
name: aos-activecampaign-performance
description: Interpret ActiveCampaign campaign and automation performance against AOS benchmarks, harnessing Active Intelligence Performance Intelligence — what is working, what is not, and what to do next. Trigger on "how is my ActiveCampaign performing", "review my campaign results", "what should I fix in ActiveCampaign", "interpret my automation performance".
scope: int-company
flavor: [company, advanced, internal]
class: intelligence
domain: diagnostic
layer: [L3, L5]
client-scope: single-client
version: 0.1.0
owner: arcanian
allowed-tools: [Read, Grep, Glob, Bash, Write]
overlay: true
overlay-product: activecampaign
overlay-mode: add
requires-core: ">=0.40.0"
args-hint: "(no args, or a focus — e.g. a campaign name, an automation, 'last 90 days')"
inputs:
  - AOS_CONFIG.md
  - client/CLIENT_CONFIG.md
  - brand/ (OFFER, POSITIONING — performance is read against the GTM intent)
  - deliverables/<YYYY-MM>/activecampaign-account-map.md
  - deliverables/<YYYY-MM>/ (prior automation / campaign / pipeline designs — the intent to measure against)
  - ontology/findings/ + ontology/recommendations/ (dedup)
  - inbox/**/*.md (exported reports, when the connector is absent)
  - activecampaign MCP tools (when the connector is present)
outputs:
  - deliverables/<YYYY-MM>/activecampaign-performance-review.md (the interpreted review)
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
tags: [activecampaign, performance, measurement, active-intelligence, L3, L5]
---

## Data access

This skill's data lives in the **granted folder** — one client's folder, the working directory. Resolve zones per `docs/data-access-router.md` and `AOS_CONFIG.md`. Never hard-code paths. Client identity from `client/CLIENT_CONFIG.md` and `AOS_CONFIG.md`.

## Language

Resolve `communication-language` and `content-language` from `AOS_CONFIG.md` (per `docs/language-context.md`). Talk in `communication-language`; write client-facing artifacts in `content-language`.

## Purpose

Read ActiveCampaign performance and turn it into a **decision** — not a metrics
dump. Campaign opens, automation completion, deal conversion, revenue
attribution mean nothing without interpretation: against the client's GTM
intent, against AOS benchmarks, and against ActiveCampaign's own **Performance
Intelligence** (which benchmarks the account against billions of platform
signals). The skill produces an interpreted review and a next-action shortlist.

**Posture:** Discovery, not pronouncement. Show the arithmetic. Separate data
confidence (is the number real?) from causal confidence (does it explain the
result?). Tag evidence (`[DATA]`, `[OBSERVED]`, `[INFERRED]`). End with *"What
did we get wrong? What's missing?"*

## Connector — activecampaign (graceful degradation)

Connector-gated on `activecampaign` (see `docs/connector-activecampaign.md`).

- **Connector present** → pull campaign performance, automation completion and
  step engagement, deal/stage conversion, and read what **Active Intelligence
  Performance Intelligence** flags (over/under-performance vs sector, and the
  creative/timing/audience factors it attributes the lift to). Tag `[DATA]`.
- **Connector absent** → **degrade, do not fail.** Interpret from exported
  reports in `inbox/`; flag a "Data gap" callout and lower causal confidence.

Never invent rates or attribution figures.

## Harnessing Performance Intelligence

ActiveCampaign's Performance Intelligence is a signal *source*, not a substitute
for judgement. This skill **reads** what it flags, then does what it cannot:
relates the flag to *this client's* GTM intent (the `brand/` offer/positioning
and the prior `deliverables/` designs), decides whether the flag matters, and
turns it into an AOS `REC`. When the Spring-2026 agent-to-user AI surfaces
unprompted recommendations, this skill is where they are triaged.

## Process

### Step 0 — Preflight

1. Confirm the granted-folder root; read `AOS_CONFIG.md`.
2. Verify `client/CLIENT_CONFIG.md`. If absent → `aos-onboard`.
3. Read the `aos-activecampaign-connect` account map and the prior `deliverables/` designs —
   performance is measured *against the intent that was designed*.
4. Scan `brand/` for the GTM intent.

### Step 1 — Gather and benchmark

Pull the performance data for the requested scope. Compare against: the design
intent (did the automation/campaign do what it was built to do?), AOS
benchmarks, and Performance Intelligence's flags. Show the arithmetic.

### Step 2 — Interpret

For each notable result — strong or weak — name the likely cause and the
confidence. Run a cross-skill check: a weak campaign may be a content problem
(`aos-activecampaign-campaign-draft`), a segment problem (`aos-activecampaign-segment-build`), a lifecycle
gap (`aos-activecampaign-lifecycle-map`), or a pipeline problem (`aos-activecampaign-pipeline`). Point to
the skill that fixes it.

### Step 3 — Emit

Write `deliverables/<YYYY-MM>/activecampaign-performance-review.md` — the
interpreted review and the next-action shortlist, each action mapped to the
skill that executes it. Emit FNDs/RECs (dedup first). Present the draft —
Accept / Revise / Regenerate.

## Output Sections

- Context + connector status
- Performance vs design intent, AOS benchmarks, and Performance Intelligence
- Interpretation — what each result means, with confidence
- Next actions — the shortlist, each mapped to its downstream skill
- **What did we get wrong? What's missing?**

## Provenance

Every artifact carries the **standard provenance block** — `docs/artifact-versioning.md` §1.

## Hard Rules

1. **Interpret, don't dump.** The deliverable is a decision, not a metrics table.
2. **Degrade, never fail** when the connector is absent; flag the gap.
3. Never claim causality from one report — triangulate; keep data confidence
   separate from causal confidence.
4. **Performance Intelligence is a signal, not a verdict** — relate every flag
   to this client's GTM intent before acting on it.
5. **Privacy** — interpret aggregate metrics; never enumerate or export contacts.
6. Single client — operate only within the granted folder.
7. Write to `deliverables/` + `ontology/`, never to `brand/`.

## Integration

- **Upstream:** `aos-activecampaign-connect`; the prior `aos-activecampaign-*` designs (the intent);
  `aos-route-question` routes ActiveCampaign performance questions here.
- **Downstream:** RECs route to `aos-activecampaign-campaign-draft`, `aos-activecampaign-segment-build`,
  `aos-activecampaign-automation-design`, `aos-activecampaign-lifecycle-map`, `aos-activecampaign-pipeline`; the core
  GTM loop (`aos-review`) consumes the findings.

## Versioning

- **v0.1.0** — initial build. The AOS benchmark bands need calibration; the
  Performance Intelligence / agent-to-user triage will firm up as those features GA.

**What did we get wrong? What's missing?**
