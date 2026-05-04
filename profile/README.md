<div align="center">

# LIQAA Cloud

Open-source video conferencing infrastructure. Built on WebRTC and LiveKit, designed for self-hosting.

[![Live](https://img.shields.io/badge/live-meet.liqaa.io-1d4ed8?style=flat-square)](https://meet.liqaa.io)
[![License](https://img.shields.io/badge/license-AGPL--3.0%20%2F%20MIT-10b981?style=flat-square)](#licenses)
[![Maintained by](https://img.shields.io/badge/by-%40tkawen-0a0d18?style=flat-square)](https://github.com/tkawen)

</div>

---

## Flagship — [`liqaa-meet`](./liqaa-meet)

Open-source video meeting platform. Self-host in 60 seconds. AI captions in 100+ languages — running entirely in your browser.

```bash
git clone https://github.com/liqaa-cloud/liqaa-meet
cd liqaa-meet && cp .env.example .env
docker compose up -d
```

Live: [meet.liqaa.io](https://meet.liqaa.io). Full guide: [SELF_HOSTING.md](https://github.com/liqaa-cloud/liqaa-meet/blob/main/SELF_HOSTING.md).

---

## SDKs

| Repo | Language | Package |
| ---- | -------- | ------- |
| [`liqaa-js`](./liqaa-js) | TypeScript | `@liqaa/js` |
| [`liqaa-php`](./liqaa-php) | PHP | `liqaa/sdk` |
| [`liqaa-python`](./liqaa-python) | Python | `liqaa` |
| [`liqaa-go`](./liqaa-go) | Go | `go get` module |

## Tooling

- [`liqaa-cli`](./liqaa-cli) — `npx @liqaa/cli`
- [`liqaa-mcp`](./liqaa-mcp) — Model Context Protocol server
- [`liqaa-vscode`](./liqaa-vscode) — VS Code extension

## Templates

- [`liqaa-template-nextjs`](./liqaa-template-nextjs) — Next.js 16 starter
- [`liqaa-template-react`](./liqaa-template-react) — React 19 + Vite starter
- [`liqaa-examples`](./liqaa-examples) — five production examples

## Specs and governance

- [`liqaa-openapi`](./liqaa-openapi) — OpenAPI 3.1 spec (single source of truth)
- [`liqaa-architecture`](./liqaa-architecture) — public ADRs and system diagrams
- [`liqaa-rfcs`](./liqaa-rfcs) — public RFC process
- [`liqaa-compliance`](./liqaa-compliance) — cross-SDK behavioural compliance suite

## Operations

- [`liqaa-status`](./liqaa-status) — public uptime probes
- [`liqaa-benchmarks`](./liqaa-benchmarks) — reproducible latency and cost benchmarks

## Community and brand

- [`liqaa-changelog`](./liqaa-changelog) · [`liqaa-roadmap`](./liqaa-roadmap)
- [`awesome-liqaa`](./awesome-liqaa) · [`liqaa-assets`](./liqaa-assets)

---

## Licenses

- **Flagship apps** (`liqaa-meet`): AGPL-3.0 — same license as Cal.com, Plausible, Mastodon
- **SDKs and tooling**: MIT — drop-in friendly for closed-source partners
- **Specs and docs**: CC-BY-4.0 / CC0-1.0 — share, fork, build on

## Maintainership

Maintained by [TKAWEN](https://github.com/tkawen). Founded and currently maintained solo by [Yaakoub HARTEM](https://github.com/hartemyaakoub) from Algiers.

PRs from the community are reviewed within 48 hours. Security reports go to [security@liqaa.io](mailto:security@liqaa.io).
