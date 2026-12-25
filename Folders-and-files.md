# Folders and files

Budgit writes to a hub, your home folder and each project folder.

| Folder or file | What it holds | In git? | Safe to delete? |
| --- | --- | --- | --- |
| Hub: `<projects root>/budgit-hub` | Shared research, lessons, project notes, ideas and decisions. Setup adds missing files and does not overwrite existing files. | Up to you. Setup adds no git rules there. | Keep it; it holds shared notes and ideas. |
| Home state: `~/.budgit/` | Setup answers, project list, session and hook records, and working files. | No. | Keep it; deleting `config.json` means running setup again. |
| Save points: `~/.budgit/checkpoints/<project>/` | Open ledger items, recent tool calls, git status and the top of `progress.md` before a long chat is compacted. Budgit keeps the newest 20 per project. | No. | Keep it; the newest save point helps a compacted chat resume. |
| Quarantine: `~/.budgit/raw/<project>/` | Raw results from `budgit scout`; only the scout reader reads them. | No. | Keep it. |
| Job launcher: `~/.budgit/bin/budgit-job` | Launcher for the daily cleanup job. Budgit rewrites it after updates. | No. | Keep it. |
| Install record: `~/.budgit/install.json` | The last Budgit version set up on this computer. | No. | Keep it. |
| Project data: `<project>/.budgit/` | Ledger, progress, project settings, plans, research, reports, verification and handover notes. Set `"track_ledger": true` in `project.json` to commit the ledger. | Mostly ignored by git. | Keep it; deleting it loses project memory. |
| Old project data: `<project>/.studio/` | The same data under Budgit's old folder name. Budgit still reads it. | As above. | Keep it; ask Claude to run `budgit migrate` to rename it. |
| Temporary worktrees | A temporary worktree outside the project when Budgit checks a clean copy. Budgit removes it afterwards. | Outside the project. | No action needed; Budgit removes it. |

The hub, home state, save points and project data are safe to delete only if you accept losing the notes, setup or project history they hold; keep them when unsure.
