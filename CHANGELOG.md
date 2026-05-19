# Changelog — AOS × ActiveCampaign overlay

All notable changes to the `aos-activecampaign` plugin. Newest first. The plugin
version is `activecampaign/.claude-plugin/plugin.json`.

## [0.1.0] — 2026-05-19

**Initial build — the AOS × ActiveCampaign first-party product overlay.**

- New overlay plugin `aos-activecampaign` — installs alongside the core `aos`
  plugin (`requires-core: ">=0.40.0"`), discovered by the core router with no
  edits to core.
- The `activecampaign` connector — the official ActiveCampaign Remote MCP
  server, per-account URL. Every skill connector-gated, all degrade gracefully
  when absent (the `aos-diagnose-lifecycle` / HubSpot pattern).
- Ten `aos-ac-*` skills:
  - `aos-ac-connect` — connection diagnostic + account inventory.
  - `aos-ac-audit` — full account audit vs AOS best practice (L5).
  - `aos-ac-taxonomy` — tag / custom-field / list taxonomy governance (L5).
  - `aos-ac-lifecycle-map` — lifecycle-stage → automation coverage map (L5).
  - `aos-ac-automation-design` — drives the AI automation-builder agent (L5).
  - `aos-ac-segment-build` — drives the AI segment-builder agent (L5).
  - `aos-ac-campaign-draft` — brand-voice campaign drafting; wraps
    `aos-draft-content` (L6/L7).
  - `aos-ac-calibrate` — calibration loop on operator edits (L6).
  - `aos-ac-pipeline` — sales pipeline / deal-stage / scoring design (L3).
  - `aos-ac-performance` — performance interpretation; harnesses Active
    Intelligence Performance Intelligence (L3/L5).
- Docs — `activecampaign-capability-map.md` (the platform surface + Active
  Intelligence agents, baked in), `connector-activecampaign.md`,
  `partnership-brief.md`.
- Published **public, dual-licensed** — a deliberate departure from the
  private/paid product-overlay norm: this overlay is a co-marketing asset for
  the AOS × ActiveCampaign partnership.
