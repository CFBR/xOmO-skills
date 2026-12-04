# OmO agent skills

The eleven built-in agents of [oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent), rewritten as portable `SKILL.md` skills so any harness that reads the Agent Skills format can use them: oh-my-pi (`omp`), pi, OpenCode, Claude Code, Codex, and others.

Each folder is self-contained: one `SKILL.md` with the agent's role, activation triggers, operating loop, output contract and guardrails. No runtime, no dependencies.

## Roster

| Skill | Role | Reach for it when |
|---|---|---|
| [sisyphus](sisyphus/SKILL.md) | Main orchestrator | Non-trivial multi-step work, open-ended requests, parallel research plus implementation |
| [hephaestus](hephaestus/SKILL.md) | Autonomous deep worker | Goals to implement end to end, no check-ins, verified against the real surface |
| [prometheus](prometheus/SKILL.md) | Planning consultant | A decision-complete plan is needed before any code |
| [atlas](atlas/SKILL.md) | Plan executor | A plan already exists and must be driven to completion |
| [sisyphus-junior](sisyphus-junior/SKILL.md) | Focused executor | One delegated slice, executed directly, verified once, stop |
| [oracle](oracle/SKILL.md) | Strategic advisor | Expensive decisions, architecture tradeoffs, debugging after two failed attempts |
| [metis](metis/SKILL.md) | Pre-planning consultant | Ambiguous or risky requests that need scope and slop control |
| [momus](momus/SKILL.md) | Plan reviewer | A go/no-go verdict on an executable plan |
| [librarian](librarian/SKILL.md) | Open-source researcher | Library docs, source, issues, permalink-backed evidence |
| [explore](explore/SKILL.md) | Codebase search | Multi-angle "where is X" searches with structured results |
| [multimodal-looker](multimodal-looker/SKILL.md) | Media interpreter | PDFs, images, screenshots and diagrams |

## How they fit

```
request
  └─ metis        classify intent, surface ambiguity and slop before planning
      └─ prometheus   write one decision-complete plan
          └─ momus        approve or reject the plan
              └─ atlas        delegate tasks, verify personally, pass the final wave
                  └─ sisyphus-junior   execute one slice
                      └─ explore / librarian / oracle / multimodal-looker   research and advice
```

sisyphus and hephaestus are the two entry points that do not need a pre-existing plan. sisyphus orchestrates; hephaestus implements end to end.

## Install

Copy or symlink the skill folders into the harness's skills directory.

```bash
# user-scoped, the Agent Skills standard directory
mkdir -p ~/.agents/skills && ln -s "$PWD"/skills/* ~/.agents/skills/

# pi and oh-my-pi
mkdir -p ~/.pi/agent/skills && ln -s "$PWD"/skills/* ~/.pi/agent/skills/

# Claude Code
mkdir -p ~/.claude/skills && ln -s "$PWD"/skills/* ~/.claude/skills/

# OpenCode
mkdir -p ~/.config/opencode/skills && ln -s "$PWD"/skills/* ~/.config/opencode/skills/

# project-scoped
mkdir -p .agents/skills && ln -s "$(pwd)"/skills/* .agents/skills/
```

Each harness reads its own directory. A project can also keep `.omp/skills`, `.pi/skills` or `.opencode/skills` next to `.agents/skills`, all pointing at the same folders.

Skills are also readable straight from this repo: point the harness at `skills/<name>/SKILL.md`.

## Harness mapping

The originals assume opencode-flavored tools. Each skill names the role, not the brand:

| Skill term | Generic meaning |
|---|---|
| `task()` | spawn a subagent |
| `todowrite` / `task_create` | the harness todo or task tool |
| `lsp_diagnostics` | language-server diagnostics for changed files |
| `explore`, `librarian`, `oracle` | the sibling skills in this repo |

Where a harness lacks a capability, degrade to the closest equivalent and say which one you used.

## Provenance

Derived from the agent definitions under `packages/omo-opencode/src/agents/` and `packages/prompts-core/prompts/` in this fork of oh-my-openagent. Upstream license: SUL-1.0 (see [LICENSE.md](../LICENSE.md)). Model-specific prompt variants upstream are collapsed into one harness-neutral skill per agent; the orchestrator skills keep the doctrine, not the model tuning.
