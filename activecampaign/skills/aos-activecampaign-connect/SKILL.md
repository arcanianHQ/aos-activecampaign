---
name: aos-activecampaign-connect
description: ActiveCampaign connection diagnostic — verifies the activecampaign MCP connector is live and inventories the account (lists, automations, pipelines, tags, custom fields, sending identity). The "what you have" map and the preflight every other aos-activecampaign-* skill depends on. Trigger on "connect ActiveCampaign", "is ActiveCampaign connected", "what's in my ActiveCampaign account".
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
args-hint: "(no args — operates on the granted folder; checks the activecampaign connector)"
inputs:
  - AOS_CONFIG.md (zone manifest + client identity)
  - client/CLIENT_CONFIG.md
  - activecampaign MCP tools (when the connector is present)
outputs:
  - deliverables/<YYYY-MM>/activecampaign-account-map.md (the inventory map + connector status)
preflight:
  - client-config
connector:
  name: activecampaign
  required: false
  degrades: true
ontology:
  consumes: [Layer]
  emits: []
privacy:
  enumerates-accounts: false
  cross-client-reads: false
safety:
  mode: mutates-state
  requires_confirmation: false
tags: [activecampaign, connector, diagnostic, inventory, preflight, L5]
---

## Data access

This skill's data lives in the **granted folder** — the folder Cowork was given access to, which **is** one client's folder (no per-client nesting). The granted-folder root is the working directory. Resolve zones (`client/`, `brand/`, `inbox/`, `deliverables/`, …) per `docs/data-access-router.md` and the `AOS_CONFIG.md` manifest at the granted-folder root. Never hard-code paths beyond the documented zone layout. Client identity is read from `client/CLIENT_CONFIG.md` and the `client` field of `AOS_CONFIG.md` — never a directory level.

## Language

Resolve `communication-language` and `content-language` from `AOS_CONFIG.md` during context assembly (per `docs/language-context.md`) — never hard-code a language. Talk to the user in `communication-language`; write client-facing artifacts in `content-language`.

## Purpose

Establish whether ActiveCampaign is reachable for this client, and — if it is —
produce the **account map**: a structured inventory of what the account already
contains. This is the **preflight** that every other `aos-activecampaign-*` skill reads
before it runs, so no downstream skill assumes a list, automation, or pipeline
that does not exist or a connector capability that is not present.

It **inventories** — it does not change anything in ActiveCampaign and does not
diagnose quality. Quality is `aos-activecampaign-audit`; this skill answers only *what is
there* and *what can be reached*.

## Connector — activecampaign (graceful degradation)

This skill is **connector-gated on `activecampaign`** (see
`docs/connector-activecampaign.md`). A connector counts as connected only if its
MCP tools are present in the session.

- **Connector present** → enumerate the live MCP tools, then inventory the
  account through them. Tag everything `[DATA]`.
- **Connector absent** → **degrade, do not fail.** Build the map from local
  material in `inbox/` (account exports, screenshots, prior notes) and from
  `client/`. Flag the gap with a "Data gap — ActiveCampaign not connected"
  callout, and give the connection steps from `docs/connector-activecampaign.md`.

Never invent list sizes, automation counts, or pipeline structures.

## Process

### Step 0 — Preflight

1. Confirm the working directory is the granted-folder root. Read `AOS_CONFIG.md`
   for the zone manifest and `client` identity.
2. Verify `client/CLIENT_CONFIG.md` exists. If not, suggest `aos-onboard`.

### Step 1 — Connector check

Determine whether the `activecampaign` MCP tools are present in the session.
**Enumerate the actual tool names available** — the MCP server exposes a working
subset of the platform (see `docs/activecampaign-capability-map.md` §3), and the
subset can change. Record exactly which capabilities the live session reaches.

### Step 2 — Inventory the account

With the connector present, inventory — in aggregate only:

- **Lists** — count, names, approximate sizes, the sending-permission boundary.
- **Tags** — count, and the apparent taxonomy (is there one? — `aos-activecampaign-taxonomy`
  is the fix if not).
- **Custom fields** — count and coverage, for contacts / deals / accounts.
- **Automations** — count, which are active, broad purpose.
- **Pipelines / deal stages** — pipelines, stages per pipeline.
- **Campaigns** — recent campaign count and cadence.
- **Sending identity** — sending domains / from-addresses if reachable.
- **Active Intelligence** — note which AI capabilities the plan/account exposes.

### Step 3 — Emit the account map

Write `deliverables/<YYYY-MM>/activecampaign-account-map.md`: connector status,
the capability list the live session reaches, and the inventory. End with the
**recommended next skill** — usually `aos-activecampaign-audit` for a quality read. Present
the map to the user.

## Output Sections

- Connector status — connected / degraded, with the reachable-capability list
- Account inventory — lists, tags, custom fields, automations, pipelines, campaigns
- Active Intelligence availability
- Data gaps — anything the connector or local material could not establish
- Recommended next skill

## Provenance

Every artifact this skill writes carries the **standard provenance block** in
its frontmatter — see `docs/artifact-versioning.md` §1. Stamp `generated_by`,
`skill_version`, `generated_date`, `aos_schema`; read `skill_version` and
`aos_schema` at write time, never hard-code them.

## Hard Rules

1. **Inventory, never mutate.** This skill does not create, edit, or delete
   anything in ActiveCampaign.
2. **Degrade, never fail** when the connector is absent — build from local
   material and flag the gap.
3. **Enumerate the live toolset** — never assume an MCP capability; record what
   the session actually reaches.
4. **Privacy** — inventory in aggregate (counts, names, sizes). Never enumerate
   or export individual contact records.
5. Single client — operate only within the granted folder.

## Integration

- **Upstream:** `aos-onboard` (scaffolds the folder, adds the connector);
  `aos-route-question` routes ActiveCampaign connection questions here.
- **Downstream:** every other `aos-activecampaign-*` skill reads the account map as its
  preflight. `aos-activecampaign-audit` is the usual next step.

## Versioning

- **v0.1.0** — initial build (AOS × ActiveCampaign overlay). The reachable-MCP-
  capability list will need refinement as ActiveCampaign expands the MCP subset.

**What did we get wrong? What's missing?**
