<p align="center">
  <img src="assets/logo/Pixel%20MAY.png" alt="MAY logo" width="720" height="240">
</p>

# MAY

**Maybe A Team You Need?** Workflow skills for coding agents: plan the work, build it, get it reviewed, prove it works.

Eleven skills and four Bash scripts for Claude Code, Codex, Pi, and Oh My Pi. Small fixes stay with one agent. Bigger work gets a coordinator, a few role workers, and a reviewer who didn't write the code. Your harness still owns models, permissions, and tools; MAY is written guidance plus small scripts, not an engine or a sandbox.

[Install](#install) · [Usage](#usage) · [How it works](#how-it-works) · [Skills](#skills) · [Runtime guide](skills/may/references/runtime.md) · [Contributing](CONTRIBUTING.md)

## Install

Install it in each harness you use, then start a fresh session.

```bash
# Claude Code (inside a session)
/plugin marketplace add Rakhulsr/MAY
/plugin install may@may

# Codex
codex plugin marketplace add Rakhulsr/MAY
codex plugin add may@may

# Oh My Pi
omp plugin marketplace add Rakhulsr/MAY
omp plugin install may@may

# Pi
pi install git:github.com/Rakhulsr/MAY
```

To update: `claude plugin update may@may`, `omp plugin upgrade`, or `pi update git:github.com/Rakhulsr/MAY` (plain `pi update` only updates Pi). Restart the harness afterwards.

## Usage

Name MAY in the prompt:

```text
Use MAY to fix login validation. Keep my changes and prove the fix
with a regression test.
```

Planning only:

```text
Use MAY to plan password reset for this app. Recommend an approach and
acceptance checks. Don't change files yet.
```

Before work starts, check that the agent actually opened `may/SKILL.md`. An agent saying "MAY is active" doesn't count.

To mix harnesses or models in one team, ask for `may-turbo`:

```text
Use may-turbo to add rate limiting to the API. Show me the available
harnesses and models and let me pick one per worker.
```

It lists what each installed CLI reports, asks you to choose for every worker, and never picks a model for you. Workers open in visible terminal panes where the host supports it.

## How it works

![MAY workflow: tier S works inline with self-review; tier M/L dispatches role workers with a read-only review and repair loop. Both end in acceptance checks, evidence, and cleanup.](assets/diagrams/workflow.svg)

The coordinator sizes the task first:

| Tier | When | Team |
|---|---|---|
| S | One area, no contract change, low risk | No workers. The coordinator does it and self-reviews, and says so |
| M | Two or more areas, a contract change, or auth/data risk | One implementer per workstream, one read-only reviewer |
| L | Phased or large work, or workers touching the same files | Implementers, a reviewer per risk, and a [phase reset](skills/may/references/phase-reset.md) between phases |

Only you can move a task to a smaller tier. Every repair goes back to review, and after two failed rounds the agent stops and asks you. Acceptance means the exact check commands ran against the current code; a missing tool counts as blocked, not passed.

`may-session.sh` keeps scratch work in a temp folder outside your project, snapshots the checkout, and flags workers that edited files outside their scope. Full rules are in the [orchestration contract](skills/may/references/orchestration.md).

## Skills

| Skill | For |
|---|---|
| [may](skills/may/SKILL.md) | Entry point: picks the workflow and maps tools per harness |
| [may-pm](skills/may-pm/SKILL.md) | Requirements, scope, acceptance criteria |
| [may-tech-lead](skills/may-tech-lead/SKILL.md) | Architecture, tradeoffs, task boundaries |
| [may-ui-ux](skills/may-ui-ux/SKILL.md) | User flows, interaction, accessibility |
| [may-frontend](skills/may-frontend/SKILL.md) | Components, client behavior, browser regressions |
| [may-backend](skills/may-backend/SKILL.md) | APIs, domain logic, data integrity |
| [may-qa](skills/may-qa/SKILL.md) | Acceptance checks and regression coverage |
| [may-security](skills/may-security/SKILL.md) | Threat modeling, auth, secrets, review |
| [may-devops](skills/may-devops/SKILL.md) | Builds, CI, deployment risk |
| [may-config](skills/may-config/SKILL.md) | Per-role model choices, written only after you approve |
| [may-turbo](skills/may-turbo/SKILL.md) | Cross-harness teams |

Each role except `may-config` also ships as a worker agent in [`agents/`](agents/) (`may:may-backend` and so on in Claude Code).

## Good to know

- MAY keeps no state between sessions. A new session starts from your code and `git status`.
- Skills are advisory. They can't force a model to follow them or isolate anything; your harness enforces permissions. Read [SECURITY.md](SECURITY.md) before handing it sensitive work.
- Scripts need Bash and Git (Git Bash on Windows). Browser checks use a browser connection you trust or the Playwright already in your project.
- Tested end to end on Claude Code with Opus on Windows. Codex and Oh My Pi have been run on real tasks; Pi agents, shared-checkout parallel writers, and cross-harness implementers are still untested with real models. See [CHANGELOG.md](CHANGELOG.md) for what changed.

## License

[MIT](LICENSE)
