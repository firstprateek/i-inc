# i.inc

[![CI](https://github.com/firstprateek/i-inc/actions/workflows/ci.yml/badge.svg)](https://github.com/firstprateek/i-inc/actions/workflows/ci.yml)
[![Rust checks](https://github.com/firstprateek/i-inc/actions/workflows/rust-check.yml/badge.svg)](https://github.com/firstprateek/i-inc/actions/workflows/rust-check.yml)
[![License: AGPL v3](https://img.shields.io/badge/license-AGPL--3.0-blue.svg)](LICENSE)

**A self-hosted company of AI engineers.** Agent employees (Claude Code, Codex, Gemini through Antigravity,
or local models) take tickets from a board, work in firewalled Linux VMs that hold no write credentials, and
hand back changes that have passed the project's checks, a fresh-context review and a done-when check.

**Status:** built and in daily use on a Mac mini, driven from a laptop and a phone. Not built yet: the
personal assistant's mail, calendar and web tools, agents asking questions mid-conversation, and MCP tools
inside sandboxes ([details](#not-built-yet)).

**[Write-up](https://pjoshi.dev/projects/i-inc/)** · **[Spec](docs/spec.md)** ·
**[Architecture](docs/architecture.md)** · **[Last full audit (T63)](docs/audit/T63-report.md)** ·
**[Try the demo](#try-it-demo-mode)**

![A conversation with an employee's agent: a streamed reply, a plan and a permission card](docs/images/conversation.png)

## In 60 seconds

- **Agents as employees.** Each has a role, a git-backed memory (its *brain*) that feeds every brief, and an
  engine it can switch when it gets stuck or runs out of quota. Every harness is driven through the
  [Agent Client Protocol](https://agentclientprotocol.com) (ACP), so adding an agent means adding an adapter,
  not a new integration.
- **A pipeline with gates, not a chat loop.** A ticket goes build → checks → fresh-context review → done-when
  check → host-side push → CI on main → report. Work that can't get through goes to the owner as a *Needs you*
  card instead of shipping.
- **Sandboxes that can't hurt you.** One walled VM per team: internet yes, home network, tailnet and other
  VMs no. Agents get a read-only GitHub token; every push is made by the host from a verified git bundle.
- **It builds itself.** 70 commits on `main` were written by i.inc's own employees and shipped through this
  pipeline (`git log --author='(i.inc)'`).

| Work board | Ticket: done-when, review and an engine switch | Company: the team |
| --- | --- | --- |
| ![Work board](docs/images/work-board.png) | ![Ticket detail](docs/images/ticket-detail.png) | ![Team](docs/images/company-team.png) |

*All screenshots are from demo mode (`I_INC_DEMO=1`): a scripted agent and made-up tickets.*

**How it was built.** I designed i.inc: the product, the spec, and the safety decisions recorded as T67, T68 and T70.
Coding agents (Claude Code, Antigravity, Codex) wrote most of the code under my direction and review, and from
mid-October i.inc's own employees took over part of that work. The commit history shows it: about two thirds of
commits carry an agent co-author trailer, and the employees' commits are authored by the i.inc bot.

## Architecture

```mermaid
flowchart LR
  Owner["Owner<br/>web app (PWA) · desktop app"]
  subgraph Host["Mac mini (host)"]
    Daemon["daemon<br/>pipeline + scheduler · SQLite event log<br/>brain wiki (FTS5) · AHP host · host-side push"]
    Deployer["deployer<br/>deploys main behind a review guard"]
    Ollama["Ollama<br/>local models"]
  end
  subgraph Sandboxes["Team sandboxes: Apple container VMs behind pf walls"]
    Team["Claude Code · Codex · Antigravity · OpenCode<br/>read-only GitHub token"]
  end
  Owner <-->|"REST · SSE · AHP over WebSocket"| Daemon
  Daemon <-->|"ACP over stdio"| Team
  Team -->|"git bundle of the checked commit"| Daemon
  Team -.->|"relay"| Ollama
  Daemon -->|"push with the bot's write token"| GitHub["GitHub"]
  GitHub -->|"CI status"| Deployer
  Deployer -->|"new release"| Daemon
```

The pure pipeline (`packages/core`) has no I/O: stages, switch rules, the scheduler and the brain's retrieval are
tested against a scripted fake ACP agent and a fake machine provider, so the whole pipeline runs in tests without
spending tokens. `apps/daemon` adds the I/O: SQLite, ACP sessions, Apple `container` machines, the GitHub App, the
AHP host behind Conversations, and Web Push. More in [docs/architecture.md](docs/architecture.md).

## A ticket's path

Low and Medium effort tickets run **Fast**; High effort runs **Thorough**
([`packages/core/src/stages.ts`](packages/core/src/stages.ts)).

| Stage | Fast | Thorough | If it fails |
| --- | --- | --- | --- |
| Plan | in the build session | its own session | |
| Build | on a fresh branch in the team's VM | same | |
| Checks | the project's recipe (lint, types, tests) | same | 3 fix attempts, then switch engine |
| Prove | | a verifier checks each done-when item | |
| Review | a fresh session sees only the ticket and the diff, and checks every done-when item | another employee, or else another engine, sees only the ticket and the diff | 2 rounds. Fast: an unmet done-when item goes to the owner, never to done. Thorough: open disagreements go in the report |
| Gates | protected paths (and, for i.inc itself, any host-run code) wait for the owner's OK, bound to the exact commit and diff | same | |
| Push | rebase, checks again, then the host pushes exactly the checked commit | same | main moved: rebase and retry |
| CI on main | the same ticket fixes a red main first | same | still red after 2 h: revert, ticket fails |
| Report | summary, facts and up to 3 follow-up tickets | same | |
| Retro | only if something went wrong (failed checks, engine switch, pushback) | lessons go to the brains and the handbook | |

Projects can instead use `owner-merges` mode: the host opens a draft PR and the owner merges it on GitHub.

## Safety model

Agents run with permissions bypassed inside their sandbox and can be prompt-injected, so the walls are outside
the agent:

- **The team is the trust boundary (T67).** One VM and one Unix user per team; agents have root inside it.
  Per-agent Unix users were rejected: root reads every user's files, so they would isolate nothing.
- **Walled VMs (T66, T70).** `pf` rules block the LAN, the tailnet and the host (except the API and Ollama
  relay ports), and one VM cannot reach another (verified on the mini). A DNS filter refuses `.ts.net` and
  `.local` names. Machines run only while the walls job has confirmed the firewall in the last two minutes.
- **No write credentials in any sandbox (T68).** A VM holds a read-only, repo-scoped token. To ship, it packs
  the checked commit into a git bundle; the host verifies it (one head, the expected sha, objects checked),
  scans it for credentials, and pushes with a write token that exists only in the daemon's memory.
- **The host runs only reviewed code.** The deployer deploys a commit on `main` only if it is owner-approved,
  from a PR the owner merged, or docs-only; anything else is skipped and the owner is alerted. Each deploy is
  smoke-tested in demo mode first and rolled back on failure.
- **What this does not stop:** agents on one team can interfere with each other's work, and in direct mode the
  checks and review run in the builder's own VM, so against a poisoned agent they are advisory. That is why
  host-run code needs the owner's OK.

A personal assistant gets tighter walls: its own VM, no root, no internet, and home data only to local models.

## Try it (demo mode)

Demo mode runs the daemon with a scripted agent and a morning's worth of made-up tickets. It needs no Mac mini,
VMs or agent sign-ins. Requires Node 22+, pnpm 10 (`corepack enable`) and [Bun](https://bun.sh).

```bash
pnpm install
pnpm --filter @i-inc/web build
I_INC_DEMO=1 pnpm --filter @i-inc/daemon start   # http://127.0.0.1:7420
```

Running it for real (Apple `container`, the walls, sign-ins, the GitHub App) is in
[docs/handoff.md](docs/handoff.md) and [docs/m1-runbook.md](docs/m1-runbook.md).

## Testing

- **208 test files, about 4,500 Vitest tests:** core 337, daemon 2,543, web 1,474, deployer 143. CI runs
  Biome, the type checks and every suite on each PR, plus CodeQL and a Rust check for the desktop app.
- **Host scripts** (the walls, launchd jobs) have their own shell tests (`pnpm test:host`).
- **Browser runs** against a local daemon (`pnpm e2e`, Playwright) and a UI checker for overlap, contrast and
  missing accessible names (`tools/ui-check`).
- **The T63 audit** reproduced every finding, mutation-checked ten critical paths (five test gaps found and
  closed) and measured growth on seeded databases: at 1,000 tickets, opening the board went from 24 requests /
  2.4 MB to 6 / 53 KB.

## Not built yet

- The personal assistant's mail, calendar and web-errand tools (its walls and errand loop are built).
- Agents asking the owner questions mid-conversation (no ACP adapter supports it yet).
- Agent teams talking to each other, and MCP tools and skills inside sandboxes.

## Docs

[Spec](docs/spec.md) (behaviour, words, safety) · [Architecture](docs/architecture.md) (what is built; wins
where it differs from the spec) · [Handoff](docs/handoff.md) (operations) ·
[Conversations design](docs/design/conversations.md) · [T63 audit](docs/audit/T63-report.md)

## License

[GNU AGPL v3.0](LICENSE) © 2026 Prateek Joshi. You may use, modify and share this software, but if you run a
modified version as a network service you must make its source available to its users.
