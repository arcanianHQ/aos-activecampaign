# AOS × ActiveCampaign

**AOS × ActiveCampaign** is a first-party **AOS product overlay** — it installs
*alongside* the core [AOS GTM plugin](https://github.com/arcanianHQ/aos-cowork-plugin)
and adds an `activecampaign` connector plus eleven `aos-activecampaign-*` skills that drive
ActiveCampaign's API and its **Active Intelligence** AI agents.

It is not a bare MCP connection. The skills are the *prompt* — they tell
ActiveCampaign's Active Intelligence agents (segment builder, automation
builder, goal-from-prompt, form generator, Performance Intelligence) exactly
what to build, governed by AOS brand intelligence and the 7+1 Layer Framework.

## Why an overlay

The core AOS plugin is shared by every client. ActiveCampaign-specific skills
deploy *on top of* it — discovered by the core router (`aos-route-question`,
table-free routing) with **zero edits to core**. See the overlay model in
[`aos-cowork-plugin/aos/docs/overlay-architecture.md`](https://github.com/arcanianHQ/aos-cowork-plugin/blob/main/aos/docs/overlay-architecture.md).

## Install

This repo is a single-plugin marketplace — the root
`.claude-plugin/marketplace.json` lists the `aos-activecampaign` plugin in
`activecampaign/`. Install it **in addition to** the core `aos` plugin.

- **Claude Cowork** — Plugins → `+` → Add marketplace →
  `https://github.com/arcanianHQ/aos-activecampaign`
- **Claude Code** — `claude plugin marketplace add arcanianHQ/aos-activecampaign`,
  then `claude plugin install aos-activecampaign@aos-activecampaign`
- **Local dev** — `claude --plugin-dir <path>/aos-activecampaign/activecampaign`

Then connect ActiveCampaign — see
[`activecampaign/docs/connector-activecampaign.md`](activecampaign/docs/connector-activecampaign.md).
The Remote MCP URL is unique per ActiveCampaign account.

## The skills

| Skill | Layer | What it does |
|---|---|---|
| `aos-activecampaign-connect` | — | Connection diagnostic — verify the connector, inventory the account. |
| `aos-activecampaign-audit` | L5 | Full account audit vs AOS best practice; scored findings + RECs. |
| `aos-activecampaign-taxonomy` | L5 | Design + enforce a disciplined tag / custom-field / list taxonomy. |
| `aos-activecampaign-lifecycle-map` | L5 | Map lifecycle stages → automation coverage; surface the gaps. |
| `aos-activecampaign-automation-design` | L5 | Design an automation — the prompt that commands the AI automation builder. |
| `aos-activecampaign-segment-build` | L5 | Turn the client's ICP into AC segments via the AI segment builder. |
| `aos-activecampaign-campaign-draft` | L6/L7 | Draft a campaign in brand voice, structured for AC (wraps `aos-draft-content`). |
| `aos-activecampaign-calibrate` | L6 | Calibration loop — learn from operator edits to AC drafts. |
| `aos-activecampaign-pipeline` | L3 | Design / audit sales pipelines, deal stages, lead + win scoring. |
| `aos-activecampaign-performance` | L3/L5 | Interpret campaign / automation performance; harness Performance Intelligence. |
| `aos-activecampaign-brief-ai` | L5/L6 | Author the paste-ready brief for AC's Active Intelligence (automation / segment / form / goal). |

See [`activecampaign/README.md`](activecampaign/README.md) for the plugin detail
and [`activecampaign/docs/`](activecampaign/docs/) for the capability map,
connector setup, and the partnership brief.

## License

Dual-licensed — see [`LICENSE`](LICENSE) and [`NOTICE`](NOTICE):

- **Apache 2.0** — code, skills, configuration, manifests
- **CC BY-SA 4.0** — prose, methodology, documentation

IP is held personally by László Fazakas. Arcanian Consulting Kft. commercialises
services around AOS but does not own the underlying IP.

---

Arcanian — <https://arcanian.com>
