<p align="center">
  <picture>
    <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/suraei/budgit/main/assets/hero-mobile-dark.svg">
    <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/suraei/budgit/main/assets/hero-mobile-light.svg">
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/suraei/budgit/main/assets/hero-dark.svg">
    <img src="https://raw.githubusercontent.com/suraei/budgit/main/assets/hero-light.svg" width="100%" alt="Budgit: Claude Code projects, on budget. Brote, a small lilac pet, sits above the prompt and says Doing fine, makes it to Monday. The status line reads: 2 in progress, 5 to do, 3 ideas, week 37 percent used, you make it">
  </picture>
</p>

# Budgit

**Make your Claude Code week last. Lose none of your asks. Ship only what was tested.**

Budgit is a Claude Code plugin that takes a project from idea to finished, in phases. It paces the work to your plan's weekly and 5-hour limits, writes down every request you make, and sends a fresh reviewer to test each piece before it counts as done. Brote, a small pixel pet above your prompt in the terminal, shows how your week is going.

It talks to you in your language (English and Spanish today) and keeps your data on your computer.

## Pick your path

| I want to... | Go to |
| --- | --- |
| Install it and run a first project | [Getting started](Getting-started) |
| See how a request travels from prompt to release | [How Budgit works](How-Budgit-works) |
| See which skill or helper acts in which phase | [Skills workflow](Skills-workflow) |
| Know what it writes, installs and sends | [Privacy and security](Privacy-and-security) |
| Understand what the pet is telling me | [Brote](Brote) |
| Watch every animation | [Brote animation bank](Brote-animation-bank) |
| Fix something that surprised me | [FAQ](FAQ) |
| See what changed | [Release notes](Release-notes) |

## Who it is for

A solo developer gets pacing, a ledger and a fresh reviewer. Someone with an idea and no code background gets plain-word questions and a design to approve before work starts. A team gets guards on every machine and several sessions that avoid doing the same item twice.

## What sets it apart

| | |
| --- | --- |
| **Pacing** | Four working levels keep your week from running dry. |
| **Memory** | A ledger keeps every request, word for word. |
| **Proof** | A fresh reviewer tests each item and answers PASS or FAIL. |
| **Control** | Guards are plain scripts that hold when the model forgets a rule. |
| **Privacy** | No telemetry, no account. Codex reviews protected code through a scanned clean copy. |

## One ask, from prompt to release

<p align="center">
  <picture>
    <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/suraei/budgit/main/assets/flow-mobile-dark.svg">
    <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/suraei/budgit/main/assets/flow-mobile-light.svg">
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/suraei/budgit/main/assets/flow-dark.svg">
    <img src="https://raw.githubusercontent.com/suraei/budgit/main/assets/flow-light.svg" width="100%" alt="From one ask to a release: you ask, the ledger saves it word for word, the budget level sets the helpers, a critic reviews the plan, Claude builds, a fresh reviewer says PASS or FAIL, and you decide to ship. FAIL goes back to build; PASS closes the item. Guards run on every tool call">
  </picture>
</p>

[How Budgit works](How-Budgit-works) explains each step.

## Install in three lines

From your shell:

```bash
claude plugin marketplace add suraei/budgit
```

```bash
claude plugin install budgit@budgit-hub
```

Type `/reload-plugins` in Claude Code, then tell Claude what you want to build. [Getting started](Getting-started) has the details for the terminal, VS Code and the desktop app.

## Who it is for

- **A solo developer** gets a week that lasts, a ledger that remembers and a reviewer that is not you.
- **Someone with an idea and no code background** gets plain-word questions, a design to approve before anything is built, and a next step at every stop.
- **A team on a Team or Enterprise plan** gets the guards on every machine and several sessions on one project without double work.

An app walks all seven phases, a game too, and a small script takes the short route: plan, build, review, retro.

## Roadmap

Planned, with no dates: tested Linux support, Windows support, and Budgit working with models other than Claude. Today Budgit is tested on macOS.

## Found a problem?

Open an issue on [the repository](https://github.com/suraei/budgit/issues). Tell us your Claude Code version (`claude --version`), your system, and the message you saw.
