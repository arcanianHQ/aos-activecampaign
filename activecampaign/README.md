# AOS × ActiveCampaign — the overlay plugin

This is the `aos-activecampaign` plugin — a first-party AOS **product overlay**.
It installs alongside the core `aos` plugin and is discovered by the core router
with no edits to core.

## Layout

```
activecampaign/
├── .claude-plugin/plugin.json    plugin manifest
├── .mcp.json                     the activecampaign connector declaration
├── skills/                       the 11 aos-activecampaign-* skills
└── docs/
    ├── activecampaign-capability-map.md   the ActiveCampaign surface, baked in
    ├── connector-activecampaign.md        connector setup + degrade behaviour
    └── partnership-brief.md               the strategic-partner positioning
```

## Overlay contract

Every skill here carries the standard AOS skill frontmatter **plus** the overlay
fields (see
[`aos-cowork-plugin/aos/docs/overlay-skill-contract.md`](https://github.com/arcanianHQ/aos-cowork-plugin/blob/main/aos/docs/overlay-skill-contract.md)):

- `overlay: true`
- `overlay-product: activecampaign` — a first-party product overlay
- `overlay-mode: add | wrap | replace`
- `requires-core: ">=0.40.0"` — the core plugin version targeted

First-party product overlay → skills keep the `aos-*` namespace (`aos-activecampaign-*`),
`owner: arcanian`, `scope: int-company`. Core never ships an `aos-activecampaign-*` skill,
so there is no collision.

## The connector

These skills are connector-gated on `activecampaign`. Every skill **degrades
gracefully** when the connector is absent — it falls back to local material in
the granted folder's `inbox/` and flags the data gap, exactly as the core
`aos-diagnose-lifecycle` does for HubSpot. See `docs/connector-activecampaign.md`.

## Driving Active Intelligence

The leverage point of this overlay: ActiveCampaign ships **Active Intelligence**
AI agents (segment builder, automation builder, goal-from-prompt, form
generator, Performance Intelligence). A bare MCP connection lets you *ask* them
things. These skills instead *direct* them — each skill composes AOS brand
intelligence (`brand/`, `content-system/`) into a precise spec, then issues that
spec as the agent's instruction. See `docs/activecampaign-capability-map.md` for
which agent each skill drives.
