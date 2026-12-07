# i.inc

[![CI](https://github.com/firstprateek/i-inc/actions/workflows/ci.yml/badge.svg)](https://github.com/firstprateek/i-inc/actions/workflows/ci.yml)
[![Rust checks](https://github.com/firstprateek/i-inc/actions/workflows/rust-check.yml/badge.svg)](https://github.com/firstprateek/i-inc/actions/workflows/rust-check.yml)

**A personal company of AI engineers running on your Mac.** Agent employees have persistent identities, isolated Linux VMs (Apple `container`), and shared + personal markdown memories ("brains"). You hand them tickets on a board or talk to them live over [ACP](https://agentclientprotocol.com) / AHP; they work through a gated pipeline across Claude, Codex, Gemini (via Antigravity), OpenCode, and local Ollama models, and hand back checked, fresh-context-reviewed, proven PRs.

> **Status:** Built and in daily use shipping its own tickets on a Mac mini, driven from a laptop and phone. The three-area UI (**Conversations**, **Work**, **Company**), indexed brain wiki, ticket pipeline, and guarded auto-deploys are live. Personal Assistant isolation and errand loops are built, but mail, calendar, and web-errand tools are not wired yet; mid-turn agent questions, inter-agent chat, and custom MCP tools/skills inside sandboxes are planned future work.

**[Project write-up](https://pjoshi.dev/projects/i-inc/)** · **[Product spec](docs/spec.md)** · **[Architecture](docs/architecture.md)** · **[T63 audit report](docs/audit/T63-report.md)**

---

## Product Tour (Demo Mode)

| Work Board | Ticket Pipeline & Sessions | Team Roster |
| --- | --- | --- |
| ![Work board](docs/images/work-board.png) | ![Ticket detail](docs/images/ticket-detail.png) | ![Team roster](docs/images/company-team.png) |

---

## Architecture

```mermaid
flowchart LR
  Owner["Owner (Web / Desktop App)"] <-->|"REST + /ahp WebSocket"| Daemon["Host Daemon (Bun / TypeScript)<br/>SQLite · Scheduler · Brain Wiki (FTS5)<br/>AHP SessionHost · Host Bundle Pusher"]
  Daemon <-->|"ACP over SSH"| VM["Per-Team Firewalled VM (Apple container)<br/>pf egress & inter-VM walls · DNS filter<br/>Read-only GitHub token"]
  VM --> Harnesses["ACP Harnesses<br/>Claude Code · Codex · Antigravity · OpenCode · Ollama"]
  Daemon -->|"Verified git bundle"| GitHub["GitHub PRs"]
  GitHub --> Deployer["Deploy Guard (apps/deployer)<br/>Verifies owner approval / merged PR / docs-only"]
```

---

## Ticket Pipeline

| Stage | What happens | Gate to advance |
| --- | --- | --- |
| **Brief** | Problem statement, `done_when` checks, and relevant Brain pages assembled | Ticket approved and queued |
| **Work** | Employee agent implements changes on a branch inside its team's VM | Clean commit and diff produced |
| **Checks** | Project lint, typecheck, and test suite run in the sandbox | Zero failing checks |
| **Fresh-context review** | Separate reviewer session inspects the diff without prior bias | Reviewer approves or blocks |
| **Proof** | Screenshots, test output, or command logs collected against each `done_when` item | Proof attached for every item |
| **Done-when** | Each acceptance criterion marked `Met` with verifiable evidence | All criteria verified |
| **Merge & deploy** | Host verifies git bundle and opens PR; deployer watches host push ledger | Owner approval / merge -> auto-deploy |

---

## Safety & Isolation Model

- **Firewalled per-team VMs (`T67`, `T70`):** Sandboxes run in isolated Apple `container` Linux VMs behind `pf` firewall rules that block inter-VM traffic, LAN access, `.ts.net`/`.local` hostnames, and host services. If firewall walls drop, the daemon stops running VMs immediately.
- **Read-only sandbox tokens & host-side bundle push (`T68`):** Sandboxes never hold GitHub write credentials. The daemon fetches a git bundle out of the VM, verifies refs and commits on the host, and pushes from host mirrors.
- **Deploy guard (`apps/deployer`):** Automatically ships new releases only for commits recorded on the host push ledger that are owner-approved, from a merged PR, or verified docs-only.

---

## Quick Start (Demo Mode) & Engineering Footprint

```bash
bun install
bun --cwd apps/web run build
I_INC_DEMO=1 bun apps/daemon/src/main.ts
# Open http://127.0.0.1:7420
```

- **Monorepo:** TypeScript across `apps/daemon`, `apps/web`, `apps/desktop`, `apps/deployer`, and `packages/core`
- **Verification:** `208` test files (`2,543+` daemon unit/integration tests, Playwright UI & accessibility audits, and mutation testing)
- **Performance (`T63`):** At 1,000 tickets, board load dropped from 24 requests / 2.4 MB to 6 requests / 53 KB, and single-ticket updates dropped from 17 requests / 1.2 MB to 2 requests / 6 KB

## License

[GNU AGPL v3.0](LICENSE) © 2026 Prateek Joshi. You may use, modify and share this software, but if you run a modified version as a network service you must make its source available to its users.
