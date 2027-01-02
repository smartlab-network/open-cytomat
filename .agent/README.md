# .agent — portable session context bundle

Context and hand-over documentation for `open-cytomat`, so work can resume on another machine — or be picked up by a
coding agent — without a synchronous hand-over. Part of the
[smartlab-network](../) repository standard.

> **Status: scaffolded on 2027-01-02.** The structure follows
> [`open-cytomat-plus/.agent`](https://github.com/smartlab-network/open-cytomat-plus/tree/main/.agent), but the
> content has not been written by the project author yet. Treat every `TODO` as an open question, not as a fact.

## Contents

| Path | Purpose | Update when |
| --- | --- | --- |
| `README.md` | restore + resume instructions (this file) | structure changes |
| `state.json` | git state, environment, active task, blockers | **every push** |
| `decisions.md` | decision log (`D1`, `D2`, …) | any design decision |
| `handoff.md` | "resume here": files to open, next steps, verification | **every push** |
| `context/` | architecture, protocol notes, device quirks | new bench knowledge |
| `artifacts/` | diffs, logs, measurements that explain a change | when evidence matters |

Read order on a new machine: `handoff.md` → `state.json` → `decisions.md` → `context/*.md`.

## Restore on a new machine

1. `git clone https://github.com/smartlab-network/open-cytomat` and check out `main` at the commit from `state.json`.
2. Install the declared dependencies (pyproject.toml).
3. Run the verification commands listed in `handoff.md`.

## Rules for the next agent

- **Update this bundle before every push.** A push whose `.agent/` describes yesterday's state is a broken build.
- Do not invent facts: if something is unknown, write `TODO:` and say what is missing.
- Never commit credentials, COM ports, host names or personal paths.
- Keep the layer boundaries: a driver imports no `sila2`, a GUI imports no driver.
