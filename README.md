# Agent Delivery Chain

Claude Code agents and skills that take an idea to deployed code with fixed roles, a budget check and hard stop rules. The prompts are written in Swedish.

## Why it was built

The files state no motivation. They define a flow: `/ide` turns an idea into a brief and a plan without building anything, `/kor` runs an approved plan with a budget check, `/klart` requires verification before commit, push and deploy, and `/dev` updates a project registry, deploys and checks the result.

The skill names are short Swedish words: `/ide` = idea to brief, `/kor` = run, `/klart` = done.

## Architecture

```mermaid
flowchart LR
    I["/ide: brief and plan"] -->|approve| K["/kor: build step by step"]
    K --> F["/klart: verify"]
    I -.-> P[planner: fable]
    K -.-> B[builder: sonnet, scout: haiku]
    F -.-> V[verifier: fable]
    V -->|FAIL twice, you approve| X[fixer: fable]
    X --> V
    F -->|PASS| G[commit, push, registry, deploy]
    D["/dev"] --> G
    K -->|over budget| S[stop and ask]
```

| Agent | Model | maxTurns | Can edit |
| --- | --- | --- | --- |
| scout | haiku | 15 | no |
| planner | fable | 20 | no |
| builder | sonnet (opus for auth, deploy, data model, hard logic) | 40 | yes |
| verifier | fable | 20 | no edit tools |
| fixer | fable | 20 | yes |

## Three design choices

1. **A model per role.** Search and building are high volume, judgement is rare, so cost follows difficulty.
2. **An independent verifier.** It has no edit tools, must answer PASS or FAIL, needs concrete evidence for FAIL, and an unrunnable check counts as FAIL.
3. **Hard stops.** `/kor` halts when projected turns exceed the estimate by more than the threshold in `delivery-budget.json` (30 %), on a maxTurns hit or when the plan must change. Verification runs at most twice before asking, and merging to main always needs a yes.

## Constraints learned the hard way

The prompts state these constraints together with their reasons:

- Agents may not start background servers or long processes, because leftover processes lock files on Windows and hang the session.
- A skill's `model` field only applies to the first turn, so `/ide` delegates planning to the planner subagent.
- `/kor` and `/klart` run subagents in the foreground so the answer arrives in the same turn, with a fallback if one starts in the background anyway.
- `/dev` verifies the site with curl, because the browser panel can require approval on every page load.

## How to run it

1. Copy `agents/`, `skills/` and `delivery-budget.json` into `~/.claude/` (check for name clashes first).
2. Create your own project registry repository with `FORMAT.md` (project file format), `STANDARDSTACK.md` (default tech choices), a `projects/` folder and `scripts/deploy-vm.sh`. These are not included.
3. Replace the placeholders `~/repos/project-registry`, `/opt/project-registry`, `my-server`, `portal.example.com`, `my-org` and `my-user`. Adapt or remove the deploy and health check steps.
4. In a project, run `/ide <idea>`, then `/kor`, then `/klart`.

Built with Claude Code under my direction.
