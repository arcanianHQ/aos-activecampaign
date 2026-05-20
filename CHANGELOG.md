# Changelog — AOS × ActiveCampaign overlay

All notable changes to the `aos-activecampaign` plugin. Newest first. The plugin
version is `activecampaign/.claude-plugin/plugin.json`.

## [0.2.0] — 2026-05-20

**New skill `aos-activecampaign-brief-ai` + naming-convention alignment.**

- New skill **`aos-activecampaign-brief-ai`** — authors the paste-ready brief
  the operator drops into ActiveCampaign's Active Intelligence chat. Four
  templates: A — automation builder, B — segment builder, C — form generator,
  D — goal-from-prompt. Schema-strict, ID-real, locale-correct, iterative
  (`-v<N>` files). The operational endpoint of the overlay — design lives
  upstream; this is what you paste.
- Calibration source for Template A: the Wellis dealer-notification automation
  (DE / FR / NL multi-language, 2026-05-20).
- **Naming convention alignment** — all 10 prior `aos-ac-*` skills renamed to
  `aos-activecampaign-*` per the AOS overlay-skill convention (`aos-<product>-*`).
  Pre-installs from v0.1.0 will route to the old names; v0.1.0 had no install
  snapshot, so the only canonical surface is v0.2.0.
- 11 skills total; capability map and READMEs updated.
- Installable snapshot: `arcanianHQ/aos-activecampaign-0-2-0` (per the
  versioned-repo-per-release convention — Cowork caches at repo level).

## [0.1.0] — 2026-05-19

**Initial build — the AOS × ActiveCampaign first-party product overlay.**

- New overlay plugin `aos-activecampaign` — installs alongside the core `aos`
  plugin (`requires-core: ">=0.40.0"`), discovered by the core router with no
  edits to core.
- The `activecampaign` connector — the official ActiveCampaign Remote MCP
  server, per-account URL. Every skill connector-gated, all degrade gracefully
  when absent (the `aos-diagnose-lifecycle` / HubSpot pattern).
- Ten `aos-activecampaign-*` skills:
  - `aos-activecampaign-connect` — connection diagnostic + account inventory.
  - `aos-activecampaign-audit` — full account audit vs AOS best practice (L5).
  - `aos-activecampaign-taxonomy` — tag / custom-field / list taxonomy governance (L5).
  - `aos-activecampaign-lifecycle-map` — lifecycle-stage → automation coverage map (L5).
  - `aos-activecampaign-automation-design` — drives the AI automation-builder agent (L5).
  - `aos-activecampaign-segment-build` — drives the AI segment-builder agent (L5).
  - `aos-activecampaign-campaign-draft` — brand-voice campaign drafting; wraps
    `aos-draft-content` (L6/L7).
  - `aos-activecampaign-calibrate` — calibration loop on operator edits (L6).
  - `aos-activecampaign-pipeline` — sales pipeline / deal-stage / scoring design (L3).
  - `aos-activecampaign-performance` — performance interpretation; harnesses Active
    Intelligence Performance Intelligence (L3/L5).
- Docs — `activecampaign-capability-map.md` (the platform surface + Active
  Intelligence agents, baked in), `connector-activecampaign.md`,
  `partnership-brief.md`.
- Published **public, dual-licensed** — a deliberate departure from the
  private/paid product-overlay norm: this overlay is a co-marketing asset for
  the AOS × ActiveCampaign partnership.
