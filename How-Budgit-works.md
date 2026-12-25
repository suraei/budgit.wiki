# How Budgit works

Budgit has four moving parts: the **phases** a project walks through, the **ledger** of your requests, the **budget levels** that pace the work, and the **guards** that hold the rules. Brote and the status line show you the result.

**On this page:** [One ask](#one-ask-from-prompt-to-release) · [Phases](#the-phases) · [Ledger](#the-ledger) · [Budget levels](#the-budget-levels) · [Helper agents](#the-helper-agents) · [Guards](#the-guards) · [Lessons](#lessons) · [ChatGPT lane](#the-chatgpt-lane)

## One ask, from prompt to release

<p align="center">
  <picture>
    <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/suraei/budgit/main/assets/flow-mobile-dark.svg">
    <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/suraei/budgit/main/assets/flow-mobile-light.svg">
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/suraei/budgit/main/assets/flow-dark.svg">
    <img src="https://raw.githubusercontent.com/suraei/budgit/main/assets/flow-light.svg" width="100%" alt="From one ask to a release: you ask, the ledger saves it word for word, the budget level sets the helpers, a critic reviews the plan, Claude builds, a fresh reviewer says PASS or FAIL, and you decide to ship. FAIL goes back to build; PASS closes the item. Guards run on every tool call">
  </picture>
</p>

| Step | What happens |
| --- | --- |
| 1. You ask | You say what you want, in your own words. |
| 2. Ledger | Budgit saves the request word for word with a number such as `R-12`. A turn cannot end while a request has no ledger entry and no answer. |
| 3. Pace | The budget level decides how many helpers may run at once. |
| 4. Plan | The work splits into small tasks, each with a test that proves it. A fresh critic reviews the plan before anything is built. |
| 5. Build | Claude builds the smallest working version first. |
| 6. Verify | A reviewer that never saw the build tests each item. A FAIL goes back to the builder. After three failed rounds on the same defects, Budgit stops and sends you a short note with the options. A PASS closes the item in the ledger. |
| 7. Release | `budgit release-check` stops while a request is open and not deferred. You decide whether to ship. |

The guards run on every tool call through all seven steps. The same ask as a sequence between the parties:

<p align="center">
  <picture>
    <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/suraei/budgit/main/assets/sequence-mobile-dark.svg">
    <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/suraei/budgit/main/assets/sequence-mobile-light.svg">
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/suraei/budgit/main/assets/sequence-dark.svg">
    <img src="https://raw.githubusercontent.com/suraei/budgit/main/assets/sequence-light.svg" width="100%" alt="One request across five parties, from a message to a closed item: you ask Claude, who saves it as R-3; the builder builds while the guards check every tool call; the verifier says FAIL once, the builder fixes it, the verifier says PASS, and Claude tells you R-3 is done with proof">
  </picture>
</p>

## The phases

<p align="center">
  <picture>
    <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/suraei/budgit/main/assets/phases-mobile-dark.svg">
    <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/suraei/budgit/main/assets/phases-mobile-light.svg">
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/suraei/budgit/main/assets/phases-dark.svg">
    <img src="https://raw.githubusercontent.com/suraei/budgit/main/assets/phases-light.svg" width="100%" alt="A project walks seven phases: validate, design, plan, build, review, launch, retro. You approve a short document after each one. A small script takes the short route: plan, build, review, retro">
  </picture>
</p>

| Phase | What happens | What you approve |
| --- | --- | --- |
| Validate | Claude checks the idea is worth building: who it is for, what exists already, the smallest version that works. | A short brief. |
| Design | Screens, flows and words, checked by design rules before you see them. | The design, with previews. |
| Plan | The work split into small tasks, each with a test that proves it. A fresh critic reviews the plan first. | The plan. |
| Build | Claude builds the tasks, smallest working version first. | Nothing yet: the review comes next. |
| Review | A reviewer that never saw the build tries to break it. PASS or FAIL. | What you see running. |
| Launch | Positioning, a README people finish, a first-run test. | The launch text. |
| Retro | What went well, what you kept correcting, lessons for next time. | The lessons. |

A small script takes the short route: plan, build, review, retro. An app or a game walks the whole road.

Each project names its smallest working version early, and new ideas wait in a "later" list until that version runs.

## The ledger

Every request you make goes into the project's ledger, word for word, with a status: to do, in progress, done. Claude cannot end a turn while one of your requests has no ledger entry and no answer. When you say something that is not a request ("thanks", "looks good"), Claude sets it aside with a short note.

<p align="center">
  <picture>
    <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/suraei/budgit/main/assets/states-mobile-dark.svg">
    <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/suraei/budgit/main/assets/states-mobile-light.svg">
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/suraei/budgit/main/assets/states-dark.svg">
    <img src="https://raw.githubusercontent.com/suraei/budgit/main/assets/states-light.svg" width="100%" alt="The life of one ledger item: open, doing, done, verified. A fresh verifier checks it. A FAIL sends it back to doing; three FAILs on the same defects stop the work and send you a short note; a PASS makes it verified and ready to ship">
  </picture>
</p>

- `budgit ledger list` shows the items.
- `budgit ledger add --phase <phase> --appetite small|medium|large --text "…"` adds one by hand (the phase and the size are required).
- An item closes only with proof: a passing test, a reviewer's PASS, or your own words.

When several Claude Code sessions work on one project, a session claims an item when it starts it (`budgit ledger start R-3`). Two sessions never build the same item, and the claim ends when the session closes. Items nobody touched for a week show as stalled.

## The budget levels

Budgit reads your plan's weekly and 5-hour limits from Claude Code. It compares the share you used with the share of the week that has passed. That gap is your pace, and it picks one of four levels:

| Level | When | Helper agents at once | Heavy work |
| --- | --- | --- | --- |
| Ample | 15 points behind pace, the 5-hour window under 40 % and the week under 60 % | 4 | Go ahead |
| Normal | Around pace | 3 | Announced first |
| Tight | 10 points ahead of pace, the 5-hour window at 70 %, or the week at 80 % | 2 | Asks you first, or waits for the reset |
| Critical | 25 points ahead of pace, or either window at 90 % | 0 (only a waiting review) | Waits for the reset |

<p align="center">
  <picture>
    <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/suraei/budgit/main/assets/pacing-mobile-dark.svg">
    <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/suraei/budgit/main/assets/pacing-mobile-light.svg">
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/suraei/budgit/main/assets/pacing-dark.svg">
    <img src="https://raw.githubusercontent.com/suraei/budgit/main/assets/pacing-light.svg" width="100%" alt="Four working levels set by your pace against the weekly and 5-hour limits: ample runs four helpers at once, normal three, tight two, critical none. The ledger, the phase gates and verification never change">
  </picture>
</p>

An example week against the pace line, with the four levels as bands:

<p align="center">
  <picture>
    <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/suraei/budgit/main/assets/chart-mobile-dark.svg">
    <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/suraei/budgit/main/assets/chart-mobile-light.svg">
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/suraei/budgit/main/assets/chart-dark.svg">
    <img src="https://raw.githubusercontent.com/suraei/budgit/main/assets/chart-light.svg" width="100%" alt="A line chart of one example week. The x axis is Monday to Sunday, the y axis the share of the weekly limit used. A dashed pace line rises from 0 to 100 percent. Shaded bands around it mark the four working levels: ample below 15 points behind pace, normal around pace, tight from 10 points ahead and critical from 25 points ahead. The use line crosses into tight on Wednesday at 54 percent, falls back to normal and ends the week at 88 percent">
  </picture>
</p>

At every level the ledger, the phase gates and verification before "done" stay the same. The level changes how much runs, never what counts as finished.

In one example week, use reaches 54 % by Wednesday while 43 % of the week has passed, so Budgit moves to tight: two helpers at once and Claude asks before heavy work. At critical it starts no new helpers apart from a waiting review. The ledger and gates never change.

You can set the level yourself with `budgit budget set tight` and hand it back with `budgit budget auto`. `budgit budget` shows the numbers behind the current level.

Budgit saves tokens too. The scans, the status line, `budgit daily` and `budgit retro-mine` run as scripts, with no model tokens. The budget level names the model for each kind of job: Opus for judgement, Sonnet for building, Haiku for mechanical work, and cheaper choices as the week tightens. Long drafts and second opinions can go to your ChatGPT account so they do not spend your Claude week.

For a team on Team or Enterprise, the guards run on every machine (commit identity, protected paths, no secrets in commits), and several Claude sessions can work on one project without building the same item twice.

## Long chats keep their place

Before Claude compacts a long chat, Budgit saves open ledger items, recent tool calls, git status and the top of `progress.md`. The save point stays in your home folder, not the project. The next session is pointed to the newest save point.

## The helper agents

Budgit ships seven helper agents: `budgit:builder`, `budgit:verifier`, `budgit:plan-critic`, `budgit:researcher`, `budgit:security-reviewer`, `budgit:persona-sim` and `budgit:scout-reader`. Each starts fresh, with no memory of the build.

<p align="center">
  <picture>
    <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/suraei/budgit/main/assets/roles-mobile-dark.svg">
    <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/suraei/budgit/main/assets/roles-mobile-light.svg">
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/suraei/budgit/main/assets/roles-dark.svg">
    <img src="https://raw.githubusercontent.com/suraei/budgit/main/assets/roles-light.svg" width="100%" alt="Which role runs at which phase: researcher, scout reader and persona sim in validate; plan critic in design and plan; the builder in build; a Codex second opinion in build, review and launch when the ChatGPT lane is on; the verifier in review; the security reviewer in review and launch">
  </picture>
</p>

The picture shows who runs when. The table adds what it cannot show: the name to call and the limit each agent works under.

| Call it as | Its limit |
| --- | --- |
| `budgit:builder` | Builds one briefed item in its own worktree, keeps a progress file and hands back commits with their tests. |
| `budgit:verifier` | The only agent that can write a PASS. It never edits product code. |
| `budgit:plan-critic` | Read only. It finds gaps; it does not fix them. |
| `budgit:researcher` | Every finding is saved with its source and date, and existing research is reused. |
| `budgit:security-reviewer` | Read only, no network. Answers HOLD or PASS, also before you install a third-party plugin. |
| `budgit:persona-sim` | Its answer is a hypothesis, never proof. |
| `budgit:scout-reader` | The only agent that reads raw web results. It returns a short digest. |

## The guards

Guards are Python hooks that run on every tool call. They cost no model tokens and hold even when the model forgets a rule. Each one either asks you or says no.

| Guard | What it stops | How to loosen it |
| --- | --- | --- |
| Commit identity | A commit to a GitHub repo signed with a real email address | Set a noreply address with `git config user.email` |
| Protected paths | Writes to files you listed in `protected_paths` (asks) | Edit `.budgit/project.json` |
| Verifier reports | Anyone but the verifier writing `.budgit/verify/` | No switch |
| Scout quarantine | Reading raw web results directly | No switch |
| Hook bypass | `git commit --no-verify` and similar (asks) | Answer yes when you mean it |
| Contract lock | Weakening the checks that define "done" (asks) | Answer yes when you mean it |
| Ledger check | Ending a turn with a request unanswered | Answer it, or set it aside with a note |
| Push reminder | Nothing: it reminds you about unpushed work | `budgit setup --force --push-after-commit never` |

## Lessons

`budgit retro-mine` reads your past Claude Code sessions on your computer and finds what you corrected, grouped by kind. It writes a private report and uses no model tokens. In the retro phase, Claude turns repeated corrections into lessons that later sessions follow.

## The ChatGPT lane

It ships off. If you have a ChatGPT account and the `codex` CLI, you can turn it on with `budgit setup --force --codex on`. It adds:

- `budgit codex draft`: long drafts with your ChatGPT account, so they do not spend your Claude week.
- `budgit codex review`: a second opinion on your changes.
- `budgit image`: images.

The lane runs read-only in a scratch folder and refuses to touch secrets or the folders you protect. A protected project's code can still get a Codex review through a scanned clean copy: see [Privacy and security](Privacy-and-security#codex-review-of-protected-code).

## Next

- [Skills workflow](Skills-workflow): which skill or helper acts in which phase.
- [Brote](Brote): the pet that shows all of this at a glance.
- [Privacy and security](Privacy-and-security): every file and hook, listed.
