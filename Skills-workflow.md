# Skills workflow

Budgit walks a project through seven phases. In each phase, a few helpers do the work: **helper agents** and **commands** that ship with Budgit, and **optional skills** that Claude uses when you have them installed.

**On this page:** [The map](#the-map) · [Phase by phase](#phase-by-phase) · [When a skill is missing](#when-a-skill-is-missing) · [Picking a skill for a job](#picking-a-skill-for-a-job)

## The map

<p align="center">
  <picture>
    <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/suraei/budgit/main/assets/skills-mobile-dark.svg">
    <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/suraei/budgit/main/assets/skills-mobile-light.svg">
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/suraei/budgit/main/assets/skills-dark.svg">
    <img src="https://raw.githubusercontent.com/suraei/budgit/main/assets/skills-light.svg" width="100%" alt="A map of which skill, helper agent or command acts in which phase. Validate: researcher, persona sim, scout and brainstorming. Design: plan critic, design check and impeccable. Plan: plan critic and writing plans. Build: test driven development and the optional Codex draft. Review: the verifier, the security reviewer, code review, verification before completion and browser checks. Launch: the humanize lint and the security reviewer. Retro: retro-mine. Optional skills are drawn dashed and are used when installed">
  </picture>
</p>

Budgit ships seven helper agents; each starts fresh with no memory of the build. Skills load by name only when a phase needs them. Optional skills are not required: when one is missing, Claude follows the plain fallback.

## Phase by phase

| Phase | Helper agents | Budgit commands | Optional skills |
| --- | --- | --- | --- |
| Validate | `budgit:researcher`, `budgit:persona-sim` | `budgit scout` | `superpowers:brainstorming`, `watch` |
| Design | `budgit:plan-critic` | `budgit design-check` | `impeccable` |
| Plan | `budgit:plan-critic` | | `superpowers:writing-plans` |
| Build | | `budgit codex draft` (ChatGPT lane, off by default) | `superpowers:test-driven-development` |
| Review | `budgit:verifier`, `budgit:security-reviewer` | | `/code-review`, `/security-review`, `superpowers:verification-before-completion`, `web-design-guidelines`, `playwright-cli` |
| Launch | `budgit:security-reviewer` | `budgit humanize-lint` | `impeccable` |
| Retro | | `budgit retro-mine` | |

What each one does:

- **Researcher.** Looks into one angle and keeps every finding with its source and date.
- **Persona sim.** Plays an end user. A hypothesis, never proof.
- **Scout.** Searches Hacker News, GitHub, arXiv or Wikipedia without keys. Only `budgit:scout-reader` reads the raw results.
- **Plan critic.** Reads a spec or plan before anything is built and finds gaps.
- **Design check.** Deterministic design gates that use no model tokens.
- **Verifier.** Runs the work on fresh state and answers PASS or FAIL. The only agent that can write a PASS.
- **Security reviewer.** Looks at a release, a new dependency or a third-party plugin before you trust it.
- **Humanize lint.** Writing checks for prose such as a README, a wiki page or a post.
- **Retro-mine.** Finds what you keep correcting in your past sessions, on your computer. In the retro phase, Claude turns the repeats into lessons.

## Helpers by phase

The seven helpers are `budgit:builder`, `budgit:verifier`, `budgit:plan-critic`, `budgit:researcher`, `budgit:security-reviewer`, `budgit:persona-sim` and `budgit:scout-reader`.

## When a skill is missing

A missing optional skill never blocks a phase. Each phase file names the plain step to do instead: ask at most four questions and recommend one option, write the failing test first, or run the check and quote its output. Claude does that step and moves on.

With a plan that has only one model, that model fills every helper role. The rules stay the same.

## Picking a skill for a job

`budgit skills` is the selector. It only prints, and it changes nothing.

- `budgit skills list` shows the registry of known skills and their status.
- `budgit skills show <id>` shows one entry.
- `budgit skills why --job design/build` names the skill for a job, with the reason, the candidates it passed over and the fallback if the first one fails. `--level tight` plans the choice for a tighter budget.

Claude runs these for you. Ask it "which skill would you use to design this screen?".

## Next

- [How Budgit works](How-Budgit-works): the phases, the ledger and the budget levels.
- [Getting started](Getting-started): install Budgit and run a first project.
