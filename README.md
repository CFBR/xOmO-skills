# xOmO-skills

The eleven built-in agents of [oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent), architected by Kim Q, packaged as portable agent skills.

Each folder under `skills/` is one agent reduced to a `SKILL.md`: its role, when to use it, its operating loop, its output contract, and its guardrails. No runtime, no dependencies, no code. Install the ones you want.

## Skills

| Skill | Role | Use it when |
|---|---|---|
| [sisyphus](skills/sisyphus/SKILL.md) | Orchestrator | Multi-step or open-ended work that needs routing, parallel research and verified delegation |
| [hephaestus](skills/hephaestus/SKILL.md) | Deep worker | A goal must be implemented end to end and proven on its real surface |
| [prometheus](skills/prometheus/SKILL.md) | Planner | A decision-complete plan is needed before any code |
| [atlas](skills/atlas/SKILL.md) | Plan executor | A plan exists and must be driven to completion |
| [sisyphus-junior](skills/sisyphus-junior/SKILL.md) | Focused executor | One delegated slice, executed directly, verified once |
| [oracle](skills/oracle/SKILL.md) | Advisor | Expensive decisions, architecture tradeoffs, debugging after two failed attempts |
| [metis](skills/metis/SKILL.md) | Pre-planner | Ambiguous or risky requests that need scope and slop control |
| [momus](skills/momus/SKILL.md) | Plan reviewer | A go/no-go verdict on an executable plan |
| [librarian](skills/librarian/SKILL.md) | Researcher | Library docs, source, issues, permalink-backed evidence |
| [explore](skills/explore/SKILL.md) | Code search | Multi-angle "where is X" questions with structured results |
| [multimodal-looker](skills/multimodal-looker/SKILL.md) | Media reader | PDFs, images, screenshots and diagrams |

They compose:

```text
metis -> prometheus -> momus -> atlas -> sisyphus-junior
explore, librarian, oracle, multimodal-looker feed any of them
```

sisyphus and hephaestus are the two entry points that need no plan. Every other skill is a helper for one of them.

## Install

Clone the repo, then link the skill folders into your harness's skills directory.

```bash
git clone https://github.com/CFBR/xOmO-skills
cd xOmO-skills

# user-scoped, the Agent Skills standard directory
mkdir -p ~/.agents/skills && ln -s "$PWD"/skills/* ~/.agents/skills/

# pi and oh-my-pi
mkdir -p ~/.pi/agent/skills && ln -s "$PWD"/skills/* ~/.pi/agent/skills/

# Claude Code
mkdir -p ~/.claude/skills && ln -s "$PWD"/skills/* ~/.claude/skills/

# OpenCode
mkdir -p ~/.config/opencode/skills && ln -s "$PWD"/skills/* ~/.config/opencode/skills/

# project-scoped, any harness that reads .agents/skills
mkdir -p .agents/skills && ln -s /path/to/xOmO-skills/skills/* .agents/skills/
```

Link only the skills you want instead of `skills/*` to keep a harness's prompt space small. Harnesses also accept a skill by path, so `skills/<name>/SKILL.md` works without copying.

## Using them

Skills load when their description matches the task, or when you name one. Naming one is the reliable switch:

```text
use the oracle skill: should this be a queue or a cron job?
use metis, then prometheus: plan the auth rewrite
```

Skills address each other by role, not by product. `task()` means the harness subagent spawn, `todowrite` its todo tool, `lsp_diagnostics` its language-server diagnostics. Where a harness lacks a capability, the skill says to use the closest equivalent and name it.

## Credit, provenance and license

The OmO suite, and the design of every agent these skills are extracted from, was architected by Kim Q at [oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent). This repository only repackages those designs as portable skills.

The skill text is derived from the agent definitions under `packages/omo-opencode/src/agents/` and `packages/prompts-core/prompts/` in that project. Model-specific prompt variants are collapsed into one portable skill per agent; the orchestration doctrine is kept, model tuning is not.

Upstream license: SUL-1.0. See [LICENSE.md](LICENSE.md).
