# FAQ

**On this page:** [Installing](#installing) · [Working with Budgit](#working-with-budgit) · [Brote and the status line](#brote-and-the-status-line) · [Updating and removing](#updating-and-removing)

## Installing

### I cannot find Budgit in the plugin marketplace

Budgit is not in Anthropic's official marketplace or its plugin directory. You add it by its GitHub name, `suraei/budgit`, and then it shows up. See [Getting started](Getting-started#1-install).

### The install command does not work

It depends on where you typed it:

| Where you typed it | What works there |
| --- | --- |
| A Claude Code session in a terminal (start one with `claude`) | `/plugin install budgit --marketplace suraei/budgit` |
| The shell prompt | `claude plugin install budgit --marketplace suraei/budgit` |
| **Customize → Plugins** in the Claude app | Nothing: that is for chat and Cowork, which cannot install Budgit. Use Claude Code. |
| The desktop app's Code tab | `/plugin` does not run there. Install once from the shell, and the desktop app picks Budgit up. |
| VS Code | `/plugins` → **Marketplaces** |

[Getting started](Getting-started#if-something-fails) has the exact messages and what each means.

### Which Claude do I need?

Claude Code 2.1.292 or newer, on a Pro, Max, Team or Enterprise plan or a Console account. The free plan does not include Claude Code. `claude --version` shows your version.

You can work in the terminal app, its VS Code extension or the Code tab of the Claude desktop app, and you need the terminal app once to add Budgit. Claude's chat and Cowork cannot install Budgit, because they refuse plugins that ship their own commands. See [Getting started](Getting-started#0-what-you-need) for the install command.

### Can I just ask Claude to install it?

Yes, if the Claude Code terminal app is installed, which means `claude --version` answers in your Terminal. In any Claude Code chat, paste:

> Install the Budgit plugin: run `claude plugin marketplace add suraei/budgit` and `claude plugin install budgit@budgit-hub`, then tell me to run /reload-plugins.

Claude runs those commands with the terminal app. The desktop app's built-in copy of Claude Code is not one Claude can run, so with only the desktop app, install the terminal app first.

### Does it work on Windows?

Windows is not supported, and the install there is untested. macOS is the tested system, and Linux may work. Tested Linux support, Windows support and models other than Claude are planned, with no dates.

### Claude cannot use any tool since I installed Budgit

Python 3 is missing. The guards cannot start, and to stay safe they block every tool. From the Terminal, run `claude plugin disable budgit@budgit-hub`, install Python (`xcode-select --install` on macOS), then `claude plugin enable budgit@budgit-hub`.

## Working with Budgit

### I typed `budgit` in my Terminal and got "command not found"

The `budgit` command is on the path inside Claude Code sessions only. Ask Claude to run it for you ("show my budgit status").

### Claude asked me to answer something before it could stop

That is the ledger check. You said something that looks like a request and it has no ledger entry yet. Claude either adds it or sets it aside with a note. If it was only a remark, say so.

### A guard said no. How do I get past it?

The message names the guard and the way out. The table in [How Budgit works](How-Budgit-works#the-guards) lists every guard and how to loosen it. Two guards have no switch on purpose: only the verifier writes PASS reports, and only the quarantined reader sees raw web results.

### Does it cost extra?

No. Budgit is free and MIT licensed. The helper agents use your Claude plan, and the budget level decides how many run at once.

### Do I need ChatGPT?

No. The ChatGPT lane ships off. Turn it on only if you want long drafts, a second opinion or images from your ChatGPT account: `budgit setup --force --codex on`.

### Does it send my data anywhere?

No telemetry and no account. Budgit goes online only when you ask (`budgit scout`, the ChatGPT lane, `budgit design-check` on a web address), and once a day it checks for a new release with a plain GET of a public file that sends only your IP address. Switch that off with `BUDGIT_NO_UPDATE_CHECK=1`. [Privacy and security](Privacy-and-security#when-budgit-goes-online) has the full list.

### Which skill does Budgit use for a job?

[Skills workflow](Skills-workflow) shows which helper agent, command or optional skill acts in each phase, and what Claude does when a skill is missing.

### Does Budgit spend my tokens?

The guards, the ledger, the budget levels, Brote and the status line are plain scripts and spend no model tokens. Budgit's instructions to Claude add a small amount of context at session start. The helper agents spend tokens when they run, and the budget level decides how many run at once.

### My week is running out. What changes?

- At **tight**, Claude runs fewer helper agents and asks before heavy work.
- At **critical**, it stops starting new work and offers to resume after the reset.

Budgit compares your use with the time gone, in the week and (on Pro and Max) in the 5-hour window: above 1.5 times the sustainable pace it goes tight (two helpers, cheaper judgement model), above 2.5 times critical (no new helpers). Plans with no 5-hour window use the weekly pace alone. On Pro and Max the status line also shows the 5-hour window next to the weekly one.

You can override the level with `budgit budget set normal` and hand it back with `budgit budget auto`.

### Can I use Budgit with only one model or one session?

Yes. That model fills every helper role, and the rules stay the same.

### Why are Claude's co-author lines missing from my commits?

Budgit's `commit-msg` hook removes them and adds a `Built-with: Budgit` line. Run `budgit watermark off` in the project to remove the hook, or `budgit watermark on --strip-only` to keep your messages clean without the extra line. See [Privacy and security](Privacy-and-security#hooks-budgit-installs).

### How do I change the language?

Budgit follows your Claude Code language, then your computer's. `budgit lang es` or `budgit lang en` sets it by hand, and `budgit lang auto` goes back to following Claude Code.

## Brote and the status line

### Brote does not show up

He draws above the prompt in the terminal only, and two things must hold:

- The folder you opened has a `.budgit` or `.studio` folder directly inside it. A subfolder of a project does not count.
- The window has at least 15 rows. Below that you get a text line and a **Notebook** button.

In the desktop app, VS Code and on mobile, use the status line and `/brote`. See [Brote](Brote#where-he-shows-up).

### I use the desktop app and see no Brote

That is expected, and there is nothing to switch on. The desktop app's Code tab does not draw Brote above the prompt. You get the status line under the prompt, and `/brote` opens the notebook. On the desktop, Brote is the floating window, and it opens by itself the next message you send in any chat after installing or updating (no new chat, no command) (`/budgit-brote status` says whether it is running); see [Brote](Brote#where-he-shows-up).

### Brote looks sick and I have barely started the week

His health follows your projected use: what you used so far, spread over the days that passed, times seven. One heavy first day projects a heavy week. He recovers as the days pass at a calmer pace.

### The line under the prompt says "no ledger here"

The line shows in any folder. Inside a project it is the project's; elsewhere it shows `no ledger here` and your plan limit. Run `/budgit-bar-probe` to see what your screen does with it. Chats opened before an update keep the old line until you reopen them.

## Updating and removing

### How do I update Budgit?

It does not update on its own, because auto-update is off for marketplaces outside Anthropic's. Run `claude plugin marketplace update budgit-hub` and then `claude plugin update budgit@budgit-hub`, and type `/reload-plugins` in open chats. You can turn auto-update on under `/plugin` → **Marketplaces** → `budgit-hub`. See [Getting started](Getting-started#updating).

### I used Budgit 0.11 when it was called "studio". Do I need to move anything?

No. Budgit reads both the old `.studio` folders and the new `.budgit` ones. When you want the new names, ask Claude to run `budgit migrate`.

### What are the folders Budgit creates?

Three places: the hub (`<projects root>/budgit-hub`, made by `budgit setup`), `~/.budgit/` in your home (settings, the project list, hook state, `checkpoints/` save points written before a chat is compacted, the `raw/` quarantine for `budgit scout`, the `bin/budgit-job` launcher that the daily cleanup job runs, which Budgit rewrites after each update, and `install.json`, which records the version this computer last set up, so each update's one-time step runs once), and a `.budgit/` folder inside each project (ledger, progress, plans, reports). The old name `.studio/` is still read; `budgit migrate` renames it. Keep all of them: deleting one loses your notes, ledger or setup. In a project, the ledger, progress, `project.json`, `reports/` and `verify/` are kept out of git by default. The full table is in the README, section [Folders Budgit creates](https://github.com/suraei/budgit#folders-budgit-creates).

### How do I turn Budgit off or remove it?

- `claude plugin disable budgit@budgit-hub` turns it off.
- `claude plugin uninstall budgit@budgit-hub` and `claude plugin marketplace remove budgit-hub` remove it.

Your projects and `~/.budgit/` stay where they were.

### Where do I report a bug?

Open an issue on [the repository](https://github.com/suraei/budgit/issues) with your Claude Code version, your system and the message you saw.
