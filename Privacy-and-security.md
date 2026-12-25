# Privacy and security

Budgit has no telemetry and no account. Your requests, your ledger and your setup stay on your computer. This page lists every file it writes, every hook it installs, and the few cases where it goes online.

**On this page:** [Files](#files-on-your-computer) · [Hooks](#hooks-budgit-installs) · [Going online](#when-budgit-goes-online) · [Codex clean copy](#codex-review-of-protected-code) · [What the guards protect](#what-the-guards-protect) · [Reporting a problem](#reporting-a-security-problem)

## Files on your computer

**Your setup and Budgit's own state** live in `~/.budgit/`:

| What | Why |
| --- | --- |
| `config.json` | Your setup answers: GitHub account, hub folder, projects folder, ChatGPT lane on or off, language. |
| `budget.json` | The latest weekly and 5-hour numbers, so the level and Brote can follow your pace. |
| `sessions/`, `agent-calls/`, `introspect/` | Which session works on which project, and per-agent call counts for the budget limits. |
| `hooks.log` and the deny log | Errors from the hooks, and the calls a guard stopped, with secrets masked. |
| `raw/` | Raw web results from `budgit scout`, kept in quarantine. Only `budgit:scout-reader` reads them. |
| `approved_prepare.json` | The setup commands for a project's checks that you approved yourself at a terminal. Claude cannot write this file. |
| `verify-seals.jsonl`, `budget.lock` | Seals that tell a genuine reviewer report from a forged one, and a lock so two sessions never write the budget at the same time. |

**Each project** has a `.budgit/` folder next to its code:

| What | In git? |
| --- | --- |
| `ledger.json`, `ledger.md`, `progress.md`, `retro.md`, `project.json`, `reports/` | No. `budgit activate` adds them to the project's `.gitignore`. They hold your requests word for word. Set `"track_ledger": true` in `project.json` if you want them committed. Files an earlier version already committed stay in git until you run `git rm --cached <file>` once and commit. |
| `inbox.jsonl`, `state.json`, logs, temporary files | No, ignored the same way. |
| `verify/` reports | No, ignored the same way as the ledger. With `"track_ledger": true` they are committed too, so the proof travels with the code. They hold the reviewer's findings, not your prompts. |

**The floating Brote** (experimental, macOS) keeps its own folder, `~/Library/Application Support/BroteWindow/`. When the app starts it creates `events.log` there.

- **What goes in:** one short line per Claude Code event, from the plugin's event hook: the kind of event (prompt, tool start, tool end, failure, stop, permission), the first 12 characters of the session id and the tool name.
- **What never goes in:** prompt text, tool input, paths or output.
- **When it goes away:** quitting the app from its menu deletes the file. If the app stops another way (you close its Terminal tab or kill it), the file stays and keeps growing a line per event until the app starts again or you delete it. Without the file the hook does nothing.

If you used Budgit 0.11 under its old name, the same files may sit in `.studio/` and `~/.studio/`. Budgit reads both and moves nothing until you run `budgit migrate`.

## Hooks Budgit installs

<p align="center">
  <picture>
    <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/suraei/budgit/main/assets/layers-mobile-dark.svg">
    <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/suraei/budgit/main/assets/layers-mobile-light.svg">
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/suraei/budgit/main/assets/layers-dark.svg">
    <img src="https://raw.githubusercontent.com/suraei/budgit/main/assets/layers-light.svg" width="100%" alt="Where the hooks sit. Your computer holds a Claude Code session; inside it, Budgit's hooks wrap every tool Claude uses: Bash, Edit, Write, Read, search, web, MCP and agents. Beside it, five moments where Budgit steps in: session start, each message, before every tool call, when a turn ends, and when the session ends">
  </picture>
</p>

**In Claude Code**, the plugin registers hooks on session start and end, on every prompt, before and after tool calls, and when Claude or a helper agent stops.

- They run `python3` scripts from the plugin folder, plus one small `sh` script, `brote-event.sh`, that only writes the floating Brote's `events.log` described above.
- They read your request and the tool call, write to the files above, and answer allow, ask or deny.
- They make no network calls.

**In your git repos**, Budgit adds one `commit-msg` hook when it creates or activates a project. The hook takes two lines out of each commit message, Claude's `Co-Authored-By` line and its "Generated with" line, and adds one `Built-with: Budgit` line with a link to this repository.

If your repo has its own `commit-msg` hook, Budgit leaves it alone and skips this step. It also skips it when `core.hooksPath` is set. If your hub folder is a git repo, `budgit setup` adds the same hook there in clean-up-only mode, with no `Built-with` line.

- `budgit watermark off` removes it and remembers your choice for that project.
- `budgit watermark on --strip-only` keeps the clean-up and drops the `Built-with` line.

**Optional:** `budgit secrets --install-hook` adds a `pre-commit` hook that runs gitleaks before each commit. You choose this per repo.

## When Budgit goes online

Only in these cases:

- **`budgit scout`** searches Hacker News, GitHub, arXiv, Wikipedia or RSS feeds you list. It needs no keys, talks only to those hosts over HTTPS, and refuses queries that carry secrets, private addresses or your protected paths.
- **The ChatGPT lane**, if you turn it on, sends the text or diff you ask about to your ChatGPT account through the `codex` CLI.
- **`budgit design-check`** pointed at a web address opens that page in a local Chrome.
- **Helper agents** (researcher, verifier, persona) can browse inside Claude Code, like Claude itself.
- **The update check** runs once a day. It is a plain GET of the public `plugin.json` on `raw.githubusercontent.com`, over HTTPS, and sends only your IP address and a standard User-Agent. It only tells you a newer release exists; it installs nothing. Turn it off with `BUDGIT_NO_UPDATE_CHECK=1` in your environment, or `"update_check": "off"` in Budgit's `config.json`.

## Codex review of protected code

Plain `budgit codex review` refuses a protected folder. Since 0.13.5 you can still get a second opinion on a protected project's **code** through a clean copy, and Codex never sees the real folder.

<p align="center">
  <picture>
    <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/suraei/budgit/main/assets/cleancopy-mobile-dark.svg">
    <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/suraei/budgit/main/assets/cleancopy-mobile-light.svg">
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/suraei/budgit/main/assets/cleancopy-dark.svg">
    <img src="https://raw.githubusercontent.com/suraei/budgit/main/assets/cleancopy-light.svg" width="100%" alt="How Codex reviews a protected project's code: you write an allow list, Budgit copies those tracked files from the last commit, scans the copy for secrets and personal data, runs Codex on it in a locked macOS sandbox, and deletes the copy after every run">
  </picture>
</p>

You run `budgit codex review --clean-copy`. Budgit then goes through five steps:

1. **Allow list.** It reads `codex-allow.txt` in the project's Budgit folder: one git pathspec per line, tracked source and tests only. Without the file, it refuses and tells you how to write one.
2. **Clean copy.** It reads those files from the last commit and writes them to a random folder under `/private/tmp/codex-clean/`. It leaves out data, keys, logs, reports and notes, even if you listed them.
3. **Scan.** It scans the copy for secrets and personal data. Any hit, or a scanner that fails, and nothing is sent.
4. **Review.** Codex runs on the copy inside a deny-by-default macOS sandbox. The sandbox reads only the copy and system files, writes only to its own scratch folder, and reaches the network only on port 443, plus DNS lookups through the system resolver.
5. **Delete.** Budgit deletes the copy after every run and saves the answer as an untrusted report.

**A risk you accept.** Codex keeps its own shell tool and reads a per-run copy of your ChatGPT login. Hidden instructions in the copied code could make it send that login out. If you suspect that, run `codex logout` and then `codex login`, which ends the old token.

`budgit codex clean-copy-offer` prints the Claude Code auto-mode entry for clean copies and a command block you run yourself. Budgit never edits your settings. The clean copy needs macOS.

## What the guards protect

- **Your email.** A commit to a GitHub repo must use your noreply address.
- **Your real data.** Paths you list in `protected_paths` need your OK before a write.
- **Secrets.** `budgit secrets` runs gitleaks and osv-scanner offline. Search queries and the ChatGPT lane refuse anything that looks like a secret.
- **Untrusted web text.** Raw results sit outside your projects and only the quarantined reader sees them, so instructions hidden in a web page never reach the main session.
- **The proof.** Only the verifier writes `verify/` reports, and Budgit seals each one, so a PASS cannot be forged by another agent.

### Full guard reference

| Guard | What it stops, and why | Turn it off |
| --- | --- | --- |
| Commit identity | A commit to a GitHub repo signed with a real email address, keeping your private address out of public history. | Set a noreply address: `git config user.email <id>+<login>@users.noreply.github.com`. |
| Protected paths | Writes to files listed in `protected_paths`; asks first so real data stays untouched. | Edit the list in `.budgit/project.json`. |
| Verifier reports | Anyone but the reviewer writing `.budgit/verify/`, which could forge a PASS. | No switch. |
| Scout quarantine | Reading raw web results directly, since web text can carry instructions. | No switch; only `budgit:scout-reader` reads them. |
| Hook bypass | `git commit --no-verify` and similar bypasses that hide problems. | Answer yes when you mean it. |
| Contract lock | Weakening the checks that define done. | Answer yes when you mean it. |
| Ledger check | Ending a turn with a request unanswered. | Answer it with `budgit ledger add --phase mvp --appetite small --text "…"`, or set a remark aside with `budgit ledger ack I-n --note "why"`. |
| Push reminder | Nothing; it reminds you about unpushed work. | `budgit setup --force --push-after-commit never` (default `ask`: Claude asks before it pushes). |

To switch every guard off for a while, run `claude plugin disable budgit@budgit-hub`.

## Reporting a security problem

Please keep the details of a vulnerability out of public issues. Open an issue that says only that you have a security report, and we will reach out to you.
