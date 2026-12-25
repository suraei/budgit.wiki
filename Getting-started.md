<p align="center">
  <picture>
    <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/suraei/budgit/main/assets/steps-mobile-dark.svg">
    <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/suraei/budgit/main/assets/steps-mobile-light.svg">
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/suraei/budgit/main/assets/steps-dark.svg">
    <img src="https://raw.githubusercontent.com/suraei/budgit/main/assets/steps-light.svg" width="100%" alt="Three steps: 1, get Claude Code and Python 3; 2, add Budgit with /plugin install budgit in a Claude Code session; 3, reload and tell Claude what you want to build">
  </picture>
</p>

Ten minutes from nothing to your first project.

**On this page:** [What you need](#0-what-you-need) · [Install](#1-install) · [Reload](#2-reload) · [Four questions](#3-answer-four-questions) · [First project](#4-start-a-project) · [Coming back](#coming-back-to-a-project) · [Updating](#updating) · [If something fails](#if-something-fails)

## 0. What you need

| You need | Check it | If it is missing |
| --- | --- | --- |
| A Claude plan with Claude Code | Pro, Max, Team or Enterprise, or a Console account. The free plan does not include Claude Code. | Upgrade your plan. |
| Claude Code 2.1.292 or newer, with its terminal app | `claude --version` prints a version such as `2.1.308 (Claude Code)` | Install it (below). `claude update` updates it; a Homebrew install updates with `brew upgrade claude-code`. |
| Python 3 | `python3 --version` prints `Python 3.x` | On macOS, `xcode-select --install`. |
| git | `git --version` | For the projects Budgit creates. |
| macOS | | The tested system. Linux may work, since the hooks only need `python3` and a POSIX shell. Windows is not supported, and the install there is untested. |

> **Claude Code only.** Budgit works in the terminal, the desktop app's **Code** tab and VS Code. Claude's chat and Cowork refuse plugins that ship their own commands, as Budgit does, so adding it under **Customize → Plugins** in the Claude app does not work.

To install the terminal app on macOS or Linux, open the Terminal and run:

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

With Homebrew, use `brew install --cask claude-code` instead. On Windows, the [Claude Code setup page](https://code.claude.com/docs/en/setup) has the PowerShell command. When it finishes, open a new Terminal window and check that it answers:

```bash
claude --version
```

You add Budgit with the terminal app, even if you then work in the desktop app's **Code** tab or in VS Code, because all three read the same settings. If you prefer not to use a terminal, the [desktop app](https://code.claude.com/docs/en/desktop-quickstart) runs Claude Code in its **Code** tab, but you still need the terminal app once to add Budgit.

## 1. Install

Budgit is not in Anthropic's official marketplace or its plugin directory, so a search there will not find it. You add it once by its GitHub name, `suraei/budgit`. Its marketplace is called `budgit-hub`.

| Where you are | Use |
| --- | --- |
| A Claude Code session in the terminal | [The one-line install](#in-a-terminal-session) |
| Your shell, no session open | [The shell command](#from-your-shell) |
| Any Claude Code chat, and you want Claude to do it | [Ask Claude](#ask-claude) |
| VS Code | [The plugins panel](#in-vs-code) |
| The Claude desktop app | [Any way above, once](#in-the-claude-desktop-app) |

### In a terminal session

Start Claude Code with `claude`, then type this at its prompt, not at the shell prompt:

```
/plugin install budgit --marketplace suraei/budgit
```

It asks you to confirm adding the marketplace, then opens Budgit's details. Choose **Install for you** so it works in every project.

### From your shell

```bash
claude plugin install budgit --marketplace suraei/budgit
```

It prints `Successfully added marketplace: budgit-hub` and then `Successfully installed plugin: budgit@budgit-hub`. The two-step form, `claude plugin marketplace add suraei/budgit` and then `claude plugin install budgit@budgit-hub`, does the same.

### Ask Claude

In any Claude Code chat, in the terminal or in the desktop app's Code tab, paste:

> Install the Budgit plugin: run `claude plugin marketplace add suraei/budgit` and `claude plugin install budgit@budgit-hub`, then tell me to run /reload-plugins.

Claude runs the Claude Code terminal app for you, so this works when `claude --version` answers in your Terminal. The desktop app ships its own copy of Claude Code, which is not on your PATH, so Claude cannot use it. If you only have the desktop app, install the terminal app first ([step 0](#0-what-you-need)).

### In VS Code

Type `/plugins` in the Claude Code panel to open **Manage plugins**. Add `suraei/budgit` on the **Marketplaces** tab, then install Budgit from the **Plugins** tab. Typing `/plugin install …` in the panel does not work there.

### In the Claude desktop app

The `/plugin` commands do not run in the Code tab: it answers `/plugin isn't available in this environment`. Ask Claude there, or use the shell command once. The desktop app on the same computer reads the same settings, so Budgit is there too. The app's **+ → Add plugins** browser only lists plugins from marketplaces you have already added.

Claude Code on the web (claude.ai/code) does not load the plugins on your computer.

## 2. Reload

In an open Claude Code session, type `/reload-plugins`. A new session works too. In VS Code the change applies without a restart.

<p align="center">
  <picture>
    <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/wiki/suraei/budgit/images/first-run-mobile.svg">
    <img src="https://raw.githubusercontent.com/wiki/suraei/budgit/images/first-run.svg" width="100%" alt="A Claude Code terminal in a demo folder. After /reload-plugins, Brote appears above the prompt and says Going well, the week just started; the status line shows no ledger here and the week at 12 percent. Then the user types an idea, and the status line shows 1 to do">
  </picture>
</p>

## 3. Answer four questions

The first time, Claude sees that Budgit has no setup yet and asks you up to four questions:

1. **Your GitHub account.** Budgit uses it to sign your commits with GitHub's private noreply address, so your real email never lands in public history.
2. **A folder for your hub.** Your ideas, research and lessons live there.
3. **A folder for your projects.** Each new project gets its own folder inside it.
4. **The ChatGPT lane.** Optional, and off unless you say yes. See [How Budgit works](How-Budgit-works#the-chatgpt-lane).

Claude saves your answers in `~/.budgit/config.json`. To change them later, ask Claude, who runs `budgit setup --force` with the new values.

## 4. Start a project

Tell Claude what you want, in your own words:

> I have an idea: a small app to plan meals for the week.

Claude creates the project folder with git and a ledger, writes your idea as the first item, and starts the first phase. From then on:

- Every request you make lands in the ledger, word for word.
- Each phase ends with a short document. You read it and say yes before the next phase starts.
- When something stops, the message tells you the next step.

## Coming back to a project

Open Claude Code in the project's folder and say what you want to do next. If you work from another folder, ask Claude to activate the project (`budgit activate <folder>`) so this session reads its ledger.

`budgit status` shows the phase you are in and what comes next. Ask Claude for it any time.

## Updating

Budgit checks once a day for a new version. A line under the prompt tells you when one is available. Budgit never installs an update on its own.

To update, one prompt is enough, in any Claude chat: ask Claude to update Budgit. It runs `claude plugin marketplace update budgit-hub`, then `claude plugin update budgit@budgit-hub`, and tells you the installed version. Your next chat uses the new version. The first session after an update completes its one-time setup.

`budgit update` prints those two commands and runs nothing. Once an update has gone through, it prints one line instead: "Budgit updated to X; your next chat uses it". In a terminal session, `/reload-plugins` is an optional extra. You can also run the two commands from the shell. In Claude Code, use `/plugin` → **Marketplaces** → your marketplace → **Update marketplace**, or `/plugin` → **Installed** → Budgit → **Update now**.

### Questions after an update

After an update, Budgit asks once:

- whether to set up the lead and team structure;
- whether to turn on the cleanup and a morning stand-up at 08:00.

Keep-alive and away mode («me voy») are on by default. Switch them off with `budgit setup --answer keepalive=no` (or `budgit job off keepalive`) and `budgit setup --answer away=no`. Cleanup and stand-up stay off without a yes. To answer later, run `budgit setup --answer KEY=yes` (or `no`, or `later`), where KEY is `structure`, `cleanup` or `standup`. For example `budgit setup --answer standup=yes`.

Manage the jobs at any time:

- `budgit job status` shows which jobs are on.
- `budgit job on keepalive` turns one on; `budgit job off keepalive` turns it off.
- `budgit busy` says whether the machine is busy. A job that finds nothing to do, or a busy machine, skips its run.

The team rules are on by default. `budgit rules list` shows the topics, and `budgit rules off <topic>` turns one off (`budgit rules on <topic>` brings it back).

## Removing Budgit

Run `claude plugin disable budgit@budgit-hub` from your shell to switch Budgit off.

## Claude desktop app

Install Budgit once from the terminal app or shell. The desktop app's Code tab shares the same settings. Its Cowork and Customize > Plugins screens cannot install Budgit.

## VS Code

In the Claude Code panel, open `/plugins`, add the Budgit marketplace on the Marketplaces tab, then install Budgit from Plugins. Reload if needed.

## If something fails

| You see | What to do |
| --- | --- |
| `claude: command not found` | The Claude Code terminal app is not installed, or not on your PATH yet. Do [step 0](#0-what-you-need), then open a new Terminal window. |
| `no such file or directory: /plugin` | You typed `/plugin` at the shell prompt. Start `claude` first and type it there, or use the `claude plugin …` commands. |
| `/plugin isn't available in this environment` | You are in the desktop app's Code tab or in VS Code. Use the steps for that place above. |
| `Unknown command: /plugin`, or a `claude plugin` error about an unknown command | Your Claude Code is too old. Run `claude update` (with Homebrew, `brew upgrade claude-code`), then check `claude --version`. |
| `Plugin "budgit" not found in marketplace` | The marketplace is not added yet. Use the `--marketplace suraei/budgit` form above, or run `claude plugin marketplace add suraei/budgit` first. |
| You cannot find Budgit in the plugin list | Budgit is not in Anthropic's marketplace. Add `suraei/budgit` first, and it shows up. |

> **If Claude cannot use any tool,** Python is almost certainly missing. The guards cannot start, and to stay safe they block every tool. Turn the plugin off from the Terminal, not from Claude, install Python, then turn it back on:

```bash
claude plugin disable budgit@budgit-hub
```

```bash
claude plugin enable budgit@budgit-hub
```

Anthropic's [Troubleshoot plugins](https://code.claude.com/docs/en/plugins/troubleshooting) page lists every other install message.

## Next

| Page | What it covers |
| --- | --- |
| [How Budgit works](How-Budgit-works) | The phases, the ledger, the levels and the guards. |
| [Brote](Brote) | What the pet above your prompt means, and where he shows up. |
