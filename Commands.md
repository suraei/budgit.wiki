# Commands

Ask Claude to run these in a Budgit project. The `budgit` command is available in Claude Code sessions, not in a plain Terminal.

| Command | What it does |
| --- | --- |
| `budgit new <name>` | Start a project with git and a ledger. |
| `budgit status` | Which phase you are in and what comes next. |
| `budgit idea "<text>"` | Keep an idea for later. |
| `budgit budget` | How the work is pacing against your plan limits. |
| `budgit secrets` | Scan for secrets and vulnerable dependencies. |
| `budgit retro-mine` | Find what you keep correcting, in a private report. |
| `budgit daily` | A morning read of your ledger: counts, batches, the order of the next version. Changes nothing. |
| `budgit housekeeping` | Lists merged worktrees and branches. Changes nothing until you add `--apply`. `--schedule on` runs it daily on macOS. |
| `budgit codex review --clean-copy` | A Codex review of a protected project's code through a clean copy. See the extras below. |
| `budgit lang` | Show or set the language of Brote and the status line (`en`, `es`, `auto`). |
| `budgit setup --force …` | Change your setup. |

Run these inside Claude Code, not a plain Terminal. To change setup, ask Claude to run `budgit setup --force`.

## Extras

| Extra | What it does |
| --- | --- |
| Other skills | Optional skills such as `superpowers:test-driven-development` and `impeccable`. Claude uses a plain fallback when one is missing. |
| ChatGPT lane | Off by default. With the `codex` CLI installed and signed in, `budgit setup --force --codex on` enables `budgit codex draft`, `budgit codex review` and `budgit image`. |
| Codex clean copy | Copies only allowed files to a scratch folder, scans them, reviews them and deletes the copy. A scan hit sends nothing. |
| Daily cleanup job (macOS) | `budgit housekeeping --schedule on` runs daily. It refuses if `BUDGIT_HOME` or `CLAUDE_CONFIG_DIR` is set, the LaunchAgents folder is not yours, or the state home is not the default. |

## Helper agents

Each helper starts fresh. `budgit:builder` builds one briefed item in its own worktree, keeps a progress file and returns commits with tests.

| Agent | Job |
| --- | --- |
| `budgit:verifier` | Tests an item on fresh state and answers PASS or FAIL. Only this agent can write a PASS. |
| `budgit:plan-critic` | Reviews a plan before anything is built. |
| `budgit:researcher` | Keeps findings with their sources and dates. |
| `budgit:security-reviewer` | Reviews releases, dependencies and third-party plugins. |
| `budgit:persona-sim` | Plays an end user; its result is a hypothesis, never proof. |
| `budgit:scout-reader` | Reads untrusted web results in quarantine and returns a digest. |

## Brote commands

Use `/brote still` to stop the animation. For the floating window, `/budgit-brote on`, `off`, `status` and `uninstall` control it. In a terminal, use `budgit brote on|off|status|stop|uninstall`.

To switch off the plugin, run `claude plugin disable budgit@budgit-hub` from your shell.
