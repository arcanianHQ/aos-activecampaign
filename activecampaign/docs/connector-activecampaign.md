# The `activecampaign` connector

Every `aos-activecampaign-*` skill is **connector-gated on `activecampaign`**. This doc is
how the connector is set up and how skills behave when it is absent.

## What the connector is

ActiveCampaign ships an **official Remote MCP server** (GA October 2025, all
plan tiers). The connector is that MCP server, reached over HTTP.

A connector counts as **connected** only if its MCP tools are actually present
in the session — the same posture the core router (`aos-route-question`) uses.
The `aos-activecampaign-connect` skill is the canonical check.

## The Remote MCP URL is per-account

There is **no central ActiveCampaign MCP URL**. Each ActiveCampaign account has
its **own unique Remote MCP URL**. Get it from:

> ActiveCampaign → **Settings** (gear icon) → **Developer** → copy the
> **Remote MCP URL**.

Because the URL is per-account, it is never hard-coded in this repo.

## Connecting

### Claude Cowork (the AOS delivery surface)

1. In Claude, open **Settings → Connectors**.
2. Browse for **ActiveCampaign** and choose it.
3. Paste the account's unique **Remote MCP URL**, click **Continue**.
4. Sign in to ActiveCampaign and approve the connection.

A Claude Pro or Max account is required to add the connector.

### Claude Code

The plugin ships `activecampaign/.mcp.json` with the server declared as:

```json
{ "mcpServers": { "activecampaign": { "type": "http", "url": "${ACTIVECAMPAIGN_MCP_URL}" } } }
```

Set `ACTIVECAMPAIGN_MCP_URL` in the environment to the account's Remote MCP URL
before starting the session. Claude Code expands the variable at load time.

## Graceful degradation — the contract

Every `aos-activecampaign-*` skill **degrades, never fails**, when the connector is absent:

- **Connector present** → pull live ActiveCampaign data through the MCP tools.
  Tag everything sourced this way `[DATA]`.
- **Connector absent** → fall back to local material in the granted folder:
  account exports, campaign/automation reports, and CRM exports in `inbox/`;
  figures stated in `client/` or the session; prior `ontology/findings/`.
  **Flag the data gap explicitly** in the deliverable (a "Data gap —
  ActiveCampaign not connected" callout) and lower causal confidence on every
  finding that would have rested on live metrics. Recommend connecting via the
  steps above for a metrics-grounded re-run.

Never invent list sizes, engagement rates, automation counts, or revenue figures
to fill the gap. A degraded run is an honest qualitative read with the gap
named — not a fabricated quantitative one.

## MCP subset vs API v3

The Remote MCP server exposes a working subset of the platform (contacts, lists,
tags, custom fields, automations, campaign performance). The full surface —
deal pipelines, scoring config, forms, ecommerce, detailed reports — lives in
**API v3** (`developers.activecampaign.com`).

When a skill needs depth the MCP server does not reach, it falls back to API v3
and **says so** in the deliverable. Per the AOS pluggable-adapter stance, the
MCP connector is preferred; the API is the depth fallback, not the default.

`aos-activecampaign-connect` records, per session, exactly which capabilities the live
connector reaches — so downstream skills never assume a tool that is not there.
