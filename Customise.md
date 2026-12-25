# Customise Budgit

## For you

| Setting | Values | Default |
| --- | --- | --- |
| Language | `en`, `es` or `auto` with `budgit lang`; `BUDGIT_LANG` can set the environment value. | Follows Claude Code, then your computer; English is the fallback. |
| Update check | `update_check: "off"` in `~/.budgit/config.json` or `BUDGIT_NO_UPDATE_CHECK=1` turns it off. | Checks once a day. |
| Push after save | `push_after_commit`: `ask`, `always` or `never`. | `ask`. |

## Per project

| Setting | Values | Default |
| --- | --- | --- |
| Private folders | `protected_dirs` in `~/.budgit/config.json` lists folders that stay private. A project can also set `"private": true` in `project.json`. | Empty list; projects are not marked private. |
| Protected paths | `protected_paths` in `.budgit/project.json` lists paths the write guard protects. | Empty list. |

## Right now

| Setting | Values | Default |
| --- | --- | --- |
| Brote floating window | `/budgit-brote on`, `off`, `status` or `uninstall`. Set `BUDGIT_FLOAT_AUTO=off` to stop it opening by itself. | Opens by itself on supported Macs. |
| Brote animation | `/brote still` stops the animation. | Animates. |
