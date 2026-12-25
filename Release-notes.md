# Release notes

To update, ask Claude in any chat to update Budgit: it runs `claude plugin marketplace update budgit-hub`, then `claude plugin update budgit@budgit-hub`, and reports the version. Your next chat uses it.

## 0.13.9.50

- **From 27 December to 6 January Brote wears a gold 2027 hat with confetti and a slow twinkle, in place of the Santa cap. From 7 January Brote is back to normal.**

## 0.13.9.49

- **In December Brote wears a Santa cap (also while asleep), with its sprout showing and the cap's tip swaying when it hops.**

## 0.13.9.48

- **Brote shows the out-of-money animation only when the account really has a billing stop. A sign-in or account problem shows the calm pause instead, and a stuck face clears by itself after 10 minutes or when another chat starts.**

## 0.13.9.47

- **A verifier can read through a newer installed copy of Budgit, and writes into the plugin install area now ask.**
- **The commit guard accepts the project's own registered test command, but only after you approve its exact text at a terminal; commands that test nothing never count.**
- **`budgit busy` answers within 5 seconds (busy-unknown exits 12: wait and retry), and the gate's full suite runs through the parallel workers, about 14 minutes instead of many hours.**
- **The plain weekly budget line says whether it comes from the app's reading or is an estimate.**

## 0.13.9.46

- **The budget line follows the account figure from the app, so it no longer shows a weekly percentage your account does not have.**
- **A serial full test run now tells you where the faster runner is.**
- **The test gate moves up to the full suite on its own when needed.**
- **A clean snapshot commit is made for the private CI push.**

## 0.13.9.45

- **Read commands are no longer asked as writes.**
- **A full test suite no longer needs a click.**
- **Protected names are checked before a push, with reviewed exceptions.**
- **CI runs only nightly, on main and by hand.**

## 0.13.9.44

- **R-1366: ledger, inbox and progress text replace private project names with their aliases on write; a strict pre-push names check (budgit names-check) refuses a push that holds one.**

## 0.13.9.43

- **R-1313: a work folder is removed when its branch lands on main, and kept when it holds untracked files.**

## 0.13.9.42

- **R-1358: skills are picked by task type, project and request words (1-3 per task, new types finance, market data, 3D, office docs); outside tools (Codex, Gemini, OpenRouter) get a use log, a health check and a quota fallback.**

## 0.13.9.41

- **R-1359: long notes go in through a file instead of the command line: ledger add, finding add and link take --text-file; tm log --text-file; new progress add and friction add.**

## 0.13.9.40

- **R-1333: One task order: urgent bugs that stop work first, then what is marked urgent, each row with its reason; pinned items in their own block.**

## 0.13.9.39

- **R-1343: notes from the coordinator now reach the registered project manager session, which takes over automatically when the earlier one has ended.**

## 0.13.9.38

- **R-1345: an item in a project with no git repository can now be closed using a sealed PASS report as evidence.**

## 0.13.9.37

- **The weekly budget figure now follows a plausible rise at once and only holds an outlier (R-1309).** Inside one reset window usage only rises, so a reading that is a small step above the kept figure is taken straight away, and only an unlikely jump is held. A lower reading from a source that was not typed no longer replaces a correct figure.

## 0.13.9.36

- **R-1343: the TM's briefs reach the PM as notes shown on its next turn, so relays no longer need anyone to type them.**

## 0.13.9.35

- **The weekly usage figure hold now ends (R-1309 follow-up).** The hold on a higher reading from the status line or the host ends 6 hours after the app's own reading, or when two different sources both report a higher figure within 30 minutes, and the line says why. A reading left by the previous build gets its 6 hours from the first reading after the update, a future or unknown time releases the hold, and the window kinds are cleaned and capped.
- **Stale local test servers can be swept (R-1322).** `budgit housekeeping procs` lists agent test servers left running (a dry run); `--stop` sends SIGTERM only. It stops only a process that carries a session marker or runs in a session worktree, never one in a private folder, and stops nothing when a lookup cannot be read. Ports you protect with `--protect-port` (or `--protect-listening`) are never touched.
- **One task order and a read-only dry run (R-1333, first step).** The order of tasks lives in one module, with a dry run that only reads; no view changes yet.
- **Stale tests and the rules preview are updated.**

## 0.13.9.34

- **The weekly usage figure follows the app's usage panel (R-1309).** A higher reading from the status line or the host no longer overwrites it; it is held and marked as possibly stale.
- **A commit right after tests run with node or npm is no longer blocked (R-1326).**
- **Looking at status or changes in a protected repo asks unless the safe form is used (R-1294).**
- **Team rule text is corrected (R-1327).**
- **A pointer or link into a protected or private folder is not checked (R-644).**
- **A test table entry for the capacity set action is fixed (r901 test fix).**

## 0.13.9.33

- **The weekly budget reset is taken, not hidden.** A reset you have used now counts, and a stale reading says its age and source.
- **The test gate adds the leak checks.** When visible text changes, the gate always adds the leak checks, and it fails closed when it cannot list the changed files.
- **The write guard catches more disguises.** It closes more ways a shell line can hide a destructive command.
- **The model cap needs a written reason for Fable.** A Fable request is honoured only with `ESCALATE-FABLE: <why>` at the start of a line. The cap logs the requested and served model for each agent, and when its check fails it lowers to the cheapest model.

## 0.13.9.32

- **A task limit per project.** You can set how many tasks run at once for each project, and it holds until your weekly reset.
- **Hook refusals are not saved as your words.** A refusal message from a hook is no longer recorded as if you had typed it.

## 0.13.9.31

- **The guard refuses risky read commands.** A read command whose arguments hold a shell expansion (a variable, a backtick, a home tilde) or a glob that could spell an option is refused.
- **A home stand-in no longer hides your live checkout.** The guard sees through it.
- **A line the guard cannot read safely counts as reaching your live checkout.**

## 0.13.9.30

- **The guard accepts a link to your own budgit.**
- **Test timings are recorded only from your main checkout.** The pinned runner writes them from the bound main checkout and nowhere else.
- **A failed Brote update never starts a bad copy.** Brote does not start a copy that failed its check, and turning Brote on keeps the version it already tried.

## 0.13.9.29

- **An open Brote switches to the new version.** At the next session start after an update, a Brote that is already open closes (keeping its window place) and the new one opens, once per version; if the new one cannot start, the old one comes back.

## 0.13.9.28

- **Brote dresses up on its days.** Moustache and small hat on 19 Nov, party hat on 29 Mar, flag on 25 Nov; it looks normal on other days. The README explains how to turn on auto-update.

## 0.13.9.6

- **The export leak gate stops flagging code and our own README text.** It still refuses the real phrases a person wrote, so a release is no longer blocked by wording that only describes shipped code.
- **`budgit ext-review`** asks an outside reviewer to check a change and now gives up after a timeout instead of waiting forever.

## 0.13.9.5

- **`budgit test --full` runs the whole suite in parallel.** It starts as many workers as your machine can spare, halves them on battery, waits outside the locks while the machine is busy, and cleans up its workers when it ends.
- **One busy rule everywhere.** The runner and the admission checks judge busy the same way: CPU above 85 % of all cores, or under 1 GB of free memory.
- **Plan and verify reviews check what varies** (0.13.9.4 notes below) now ship in this release together with the parallel runner.
- **Fewer tokens per session.** Each brief carries a call cap that is enforced, agents that carry every tool need a stated reason, and the text a session starts with shrinks from 22.9 KB to 4.0 KB on real-size data.
- **Leftover processes get closed.** A process a helper agent leaves behind is closed, its owner read from the environment only, and the daily sweep closes only fully-marked orphans.
- **`budgit export <folder> --check` on a missing or empty folder** now says to run `budgit export` first instead of crashing.
- The timing test for the status line now compares against a bare start on the same machine, so it no longer fails on a loaded computer.

## 0.13.9.4

- **Plan and verify reviews check what varies.** They list what changes per machine and user, walk 3 different users through the design, and flag local figures used as constants.
- **`budgit varies <file>`** checks a brief or plan file for a figure measured on one machine and used as a constant, and exits 1 when it finds one.

## 0.13.9.3

- **Read-only git commands pass the report-folder guard.** A plain git read (status, log, diff and similar) with known options is allowed; anything else is still refused.
- **`budgit --version`** prints the version of the installed plugin.
- **`budgit setup --pending`** lists the setup questions that are still unanswered, and prints nothing when none are left.
- **The structure answer honours `--project`.** With an explicit project folder the answer applies to that folder; without the flag it uses the current one.

## 0.13.9.2

- **Answering yes inside a project's chat now works.** Budgit makes it the lead for that project and opens a separate coordinator chat on its own; each chat it opens is top level, never nested in another.
- **No silent single chat.** If the app cannot open chats, Budgit asks first and says how to allow it; one chat for everything only if you pick it.

## 0.13.9.1

- **A yes to team structure now sets it up.** The chat where you answer becomes the lead; it opens one chat per project (or leads them all itself when it cannot open chats), and each project chat records itself as that project's lead. Nothing to type.

## 0.13.9

- **The update says when it takes effect.** After an update, `budgit update` prints one line: "Budgit updated to X; your next chat uses it".
- **Keep-alive and away mode («me voy») are on by default.** Switch them off with `budgit setup --answer keepalive=no` (or `budgit job off keepalive`) and `budgit setup --answer away=no`.
- **After an update, Budgit asks once about the rest.** It asks whether to set up the lead and team structure, and whether to turn on the daily cleanup and a morning stand-up at 08:00; both stay off without your yes. Answer later with `budgit setup --answer cleanup=yes` (or `no`, `later`; keys are structure, cleanup, standup).
- **No checks card on an empty project.** A project with nothing in it no longer gets a card proposing checks.
- **The team rules are on by default.** Turn a topic off with `budgit rules off <topic>`, back on with `budgit rules on <topic>`; `budgit rules list` shows them.
- **New `budgit job status`, `budgit job on` and `budgit job off`** for the cleanup, keep-alive and stand-up jobs. A job checks first whether it has anything to do, and skips the run if not.
- **New `budgit busy`.** It says whether the machine is busy (CPU or memory) so heavy work can wait.
- **Known gap.** The rules block does not yet show your own settings (language, standing permissions, protected projects); that arrives in the next version.

## 0.13.8

- **Test and lint checks are detected and offered for you.** New projects and updated projects now get their test and lint commands detected and offered as one question in the chat; one click approves them.
- **A first design review waits instead of failing.** A design review with no approved baseline yet now waits for your approval of the captures instead of failing.

## 0.13.7

- **Brote no longer flies to the bottom-left corner after you switch tab, app or Space.** He waits for the window to settle (a short recheck after 0.6 s, another after 3 s) and then walks with the walking animation.
- **A plain script syntax check is no longer refused.** `bash -n` or `sh -n` with a system shell (from /bin, /usr/bin, /opt/homebrew/bin or /usr/local/bin) now runs without the home-folder guard stopping it.
- **New README and wiki.** The README shows how Budgit works in animated pictures. The details moved to the wiki, with new pages: Using Budgit well, Task management, Folders and files and Customise.

## 0.13.6

- **Brote stays where you put him, keeps off the middle of the Claude window, and climbs and flies more.** Drop him in a corner and he wanders only a little around it, then comes back after every outing. He keeps off the middle of the Claude window and its input box (and the same for terminals and editors), unless you put him there yourself. He now climbs up the side of the screen, flies up to a corner and hovers, and goes back home. This needs no new permission.
- **The daily cleanup job now survives updates.** Budgit rewrites a small launcher at the first session after each update, with no command to run.
- **`budgit housekeeping --schedule on` is stricter.** It refuses when BUDGIT_HOME or CLAUDE_CONFIG_DIR is set, when the LaunchAgents folder is not yours, or when the state home is not the default. A rebuilt job keeps only its time, Nice, low-priority IO and BUDGIT_HOME, and bad values fall back to 09:30. Off macOS the step does nothing.
- **The README has a new "Folders Budgit creates" section.**
- **Budgit saves a checkpoint before Claude compacts a long chat.** Just before compaction it writes down where the work was: the open items, the last tool calls, the git state and the top of the progress file. When the next session starts after a compaction, it is pointed to the newest checkpoint so it can pick up where the work stopped. Checkpoints are kept in your per-user Budgit folder, never in the project, and the newest 20 per project are kept.
- **A new builder helper agent for briefed build work.** The builder takes a written brief (goal, files, tests, call budget) and builds it with the same rules every time: edit with the file tools, one plain command at a time, commit only after green tests, and hand back a clear list. A brief template comes with it.

## 0.13.5

- **Codex can review a protected project's code through a clean copy.** `budgit codex review --clean-copy` reads the allow list you write in the project's Budgit folder (`codex-allow.txt`, one git pathspec per line, tracked source and tests only), copies those files from the last commit into a random folder under `/private/tmp/codex-clean/`, leaves out data, keys, logs, reports and notes even if listed, scans the copy for secrets and personal data, runs Codex on it inside a deny-by-default macOS sandbox that can read only the copy and system files, write only its own scratch folder, and reach the network only on port 443, plus DNS name lookups through the system resolver, and deletes it every time. Any scan hit sends nothing. Known risk you accept by using it: Codex keeps its own shell tool and reads a per-run copy of your ChatGPT login, so hidden instructions in the copied code could make it send that login out; if you suspect that, run `codex logout` and then `codex login`, which ends the old token. Without an allow list it refuses and says how to write one. `budgit codex review` without the flag still refuses a protected folder. `budgit security plan` keeps the Codex reviewer on a protected path when an allow list exists. `budgit codex clean-copy-offer` prints the Claude Code auto-mode entry for clean copies and a command block you run yourself; Budgit never edits your settings.
- **Safer copy checks.**
- **`budgit export` no longer refuses ordinary words.** A private project whose folder name is a common word stops blocking the leak gate.

## 0.13.4

**Budgit checks for a new release once a day.** It does a plain GET of the public `plugin.json` on `raw.githubusercontent.com`, from a background process, and the line under the prompt says when a newer release is waiting. The request sends only your IP address and a standard User-Agent. Turn it off with `BUDGIT_NO_UPDATE_CHECK=1` in your environment or `"update_check": "off"` in Budgit's `config.json`.

## 0.13.3

There is no 0.13.2 release: 0.13.3 carries everything prepared for it.

**In short:** a daily report, a safe clean-up of finished work, one list of all your projects with limits, decision cards, and guards that always ask before risky writes and destructive git commands.

**`budgit daily` is a morning read of your ledger.** It shows the counts of the day, batches of related items, probable duplicates (by id), the order of the next version with Class A first, and a preview of the housekeeping clean-up. It uses no network and no model tokens, and it never writes the ledger. `budgit daily NAME` reads one project of your list and `--all` reads every project; `--json` gives the same as JSON. If git was not checked, the preview says "not checked" instead of 0. A private project shows only a masked label and counts, and a private name never appears in any output. Once a day, the session start also offers it in one line.

**`budgit housekeeping` tidies finished work.** It counts what is in flight, then lists the worktrees that are merged, clean and idle, and the merged branches. It changes nothing until you add `--apply`; then it runs only `git worktree remove` and `git branch -d`. Folders you list as protected are skipped.

**One list of all your projects.** `budgit portfolio` shows every project in one read-only view (`add`, `pm`, `off`, `on` and `protect` keep the list), and a protected project shows counts only, under the label "private". `budgit capacity` shows how many items may run at once and how the limit is shared between projects. `budgit ledger start` now stops at a project's limit unless you use `--expedite` for the one urgent slot, or `--override-by` with the input where you said to go ahead. `budgit ledger match` tells which existing items a new input belongs to, so you match first and add second.

**`budgit triggers` lists the decisions waiting for you.** Each card comes with a default that applies if nobody answers, at most three show a day, and the urgent ones come first. The session start says once a day that decisions are waiting.

**Risky writes and destructive git commands always ask.** In every session, with or without protected data, Budgit asks before a command or a Write or Edit changes a place that runs code later: shell startup files, git hooks and git config, package-manager config such as `.npmrc`, launch agents, `.ssh` and Claude's own settings and hooks. It also asks before a git command that throws work away, such as `reset --hard`, `clean`, `checkout --` or `-f`, `restore`, `stash drop`, `branch -D`, `push --force` and `reflog expire`. A plain read, such as `git status` or `git log`, stays silent. These guards only ask; they never allow anything another guard refuses.

**Tidier folders.** `budgit layout` lists documents saved outside a project's data folder and moves them in with `--move --yes`; `--undo` puts them back. `budgit hub --move-research` moves an older hub's research notes into the hub's data folder (a dry run unless you add `--yes`). `budgit relocate` plans, applies and undoes moving every project to one folder.

**More helpers.** Each one only reports until you add `--apply`. `budgit sweep` lists stuck claims, removable worktrees, ended sessions and stray processes. `budgit upgrade --check` lists what a project needs to match this Budgit, and `--apply` does it, skipping a busy project and keeping an undo record. `budgit merge-close` closes the items whose work landed on main, as a dry run unless you add `--apply`. `budgit admit` says go, wait or refuse for one more lane or suite from the machine's load, and `budgit suite` runs a project's full test suite in a queue shared by the whole machine, and skips a tree that already passed.

## 0.13.1

**In short:** the floating Brote opens by itself on macOS, the status line everywhere and in plain text, update notices, a hidden-character check, a skills selector that only prints, private projects kept private, and a clearer README and wiki.

**The floating Brote ships ready to run and opens by itself** (macOS). The next message you send in any chat after installing or updating (no new chat, no command) opens the floating Brote: the prebuilt app that comes inside the plugin is copied and opens with your Claude sessions, and it closes by itself about two minutes after the last one ends. `/budgit-brote off` closes him and keeps him off for good (no update turns him on again), `/budgit-brote on` brings him back, `/budgit-brote status` says whether he is running and `/budgit-brote uninstall` removes every file it wrote; the same words work in a terminal as `budgit brote on|off|status|stop|uninstall`. A chat that was already open when you updated keeps the old plugin until you reopen Claude, start a new chat or run `/reload-plugins`. No build step, no extra macOS permission. He paces calmer, walks while Claude works, rotates five reactions to a click, fetches a thrown book and wakes up in his bed. Tested on Apple chips; the Intel half is built but not yet run on an Intel Mac.

**The line under the prompt shows in every folder and is plain text.** Inside a project it shows that project's line; anywhere else it shows your plan limit. `/budgit-bar-probe` tells what your screen does with it.

**Budgit tells you when there is an update.** The line says when the Budgit loaded in this chat is older than the one on disk ("reopen") or when a newer release is waiting. `budgit update` prints the update commands and never runs them; `budgit update --check` asks the public repo once. After you update, open new chats: chats opened before the update keep the old line until you reopen them.

**`budgit migrate-install`** moves an install from a live folder to the public marketplace. It shows the commands and runs them only after you answer yes at a terminal. It disables the old plugin and does not delete it.

**Approval shows the commands safely.** Control characters appear as text, with a short digest of what you approve.

**`budgit lint` finds hidden characters.** Invisible, zero-width and look-alike characters in tracked files, file names and commit messages, one line per code point. It keeps the legitimate ones (emoji joiners, right-to-left marks). `budgit lint --fix` shows a diff first and removes only the rest. `budgit release-check` and the public export warn about leftovers.

**`budgit release-check` is the scope gate before a release.** It stops while a request is open or in progress and not deferred.

**Skills you can see before they load.** `budgit skills list`, `show`, `why`, `check` and `load-plan` say which skill fits which job and what it costs in context. They only print; nothing changes your settings. `budgit security plan --trigger T1` to `T4` prints which reviewers a change needs, by budget level.

**User-simulation runs scale with your budget.** Five runs when ample, three when normal, one when tight, always with the spread. `budgit hypotheses` keeps each hypothesis with its score.

**Private projects stay private in Brote's live feed.** A project under a `protected_dirs` folder, or with `"private": true`, shows counts only, under the name "private".

**A clearer README and wiki.** Install comes first, in one line, with the other ways folded below it. New pictures show the three install steps and the seven phases, and Brote moves on the page. The FAQ is grouped by topic.

**Where Brote shows up, said plainly.** Above the prompt in the terminal, when the folder you opened has a `.budgit` or `.studio` folder directly inside it. The desktop app shows the status line and `/brote`; there, Brote is the floating window, which opens by itself.

## 0.13.0

**In short:** a new status line, a floating Brote that follows Claude, safer privacy defaults, and install steps from zero.

**A new status line.** One row under the prompt shows what is in progress, what is to do, your ideas, a six-cell bar of the week, and either "you make it" or the day and hour your week runs out:
`budgit  ✿ 2 in progress ⁘ 5 to do ✧ 3 ideas ┊ ▰▰▱▱▱▱ 37 % · you make it`
Type `/budgit-colour-probe` to see it with colour codes once and check whether your screen draws colours.

**The floating Brote follows Claude** (experimental, macOS). While Claude works he sits at a little desk and the laptop screen shows what Claude is doing: writing code, reading, searching, running a command or thinking. When Claude finishes, asks you something or waits for a permission while you are in another app, he turns to you with a quiet peach badge, with no sound and no notification. In free time he jumps rope, has tea or takes a nap. See every one in the [Brote animation bank](Brote-animation-bank).

**The floating Brote grew a book and a notebook** (experimental, macOS). Brote's book is now a second little object you can drag and throw, and the notebook panel opens below him with your tasks laid out. Build it from `experimental/brote-float/`.

**Brote has moods** (experimental, macOS). Tap the floating Brote a few times in a row while he is drained: at the first tap he grumbles, at the second he gets annoyed, and at the third he gets angry, runs away from your pointer, calms down and comes back. He runs away at most three times an hour.

**Safer and more honest privacy.**
- A project's ledger, notes and reports stay out of git by default. Set `"track_ledger": true` in `project.json` to commit them.
- Text from your project reaches Claude on one line, inside a fenced block, so a stray line in a file cannot pose as an instruction.
- Command flags must be spelled out in full. A shortened flag can no longer slip past a guard.
- Approving a project's setup commands takes you at a terminal. Budgit shows you the commands and asks you to confirm. From inside Claude it gives you the exact command to run in your Terminal instead.
- The weekly numbers from several sessions merge instead of overwriting each other, so the level stops flipping.
- `budgit setup --force` keeps every answer you do not pass again.
- Transcript folders you want `comply` and `retro-mine` to skip go in `exclude_dirs` in `~/.budgit/config.json`.

**Language.** When Claude Code has no language set, Budgit now follows your computer's preferred languages before falling back to English.

**The kickoff names optional skills, each with a fallback.** stop-slop for public English text, taste-v2 and high-end-visual-design for landing pages, frontend-slides for decks, diagram-design and dataviz for diagrams and charts, threejs for 3D, and watch and playwright-cli for research. If one is not installed, the phase uses its plain fallback. Scrapers that need your own account or key are never defaults.

**Install steps from zero.** [Getting started](Getting-started) now begins with getting Claude Code, then gives a one-line install for the terminal and the shell, a prompt to ask Claude to install it, the steps for VS Code and the desktop app, what each install error means, and [how to update](Getting-started#updating).

## 0.12.0

The first public version: the plugin under its new name Budgit, Brote above the prompt, the plain status line, items claimed by the session working on them, every message in English and Spanish, the `commit-msg` clean-up hook, a guided first run, and the floating Brote as an experimental macOS extra.
