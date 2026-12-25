<p align="center">
  <picture>
    <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/suraei/budgit/main/assets/brote-mobile-dark.svg">
    <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/suraei/budgit/main/assets/brote-mobile-light.svg">
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/suraei/budgit/main/assets/brote-dark.svg">
    <img src="https://raw.githubusercontent.com/suraei/budgit/main/assets/brote-light.svg" width="100%" alt="Brote in his seven states, each with the projected weekly use it stands for: plenty of room, on pace, tight, tired, drained, sick, and asleep when the quota is gone">
  </picture>
</p>

# Brote

Brote is a small lilac pixel pet with a leaf on his head. In the Claude Code terminal he sits above your prompt and shows, at a glance, how your week is going. He costs no model tokens: a script feeds him your numbers and he draws himself.

**On this page:** [Mood](#what-his-mood-means) · [Where](#where-he-shows-up) · [Play](#playing-with-him) · [Notebook](#the-notebook) · [Status line](#the-status-line) · [Language](#his-language)

## What his mood means

An example week, day by day. His mood follows your projected use, so a heavy start shows early and fades as the pace eases:

<p align="center">
  <picture>
    <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/suraei/budgit/main/assets/week-mobile-dark.svg">
    <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/suraei/budgit/main/assets/week-mobile-light.svg">
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/suraei/budgit/main/assets/week-dark.svg">
    <img src="https://raw.githubusercontent.com/suraei/budgit/main/assets/week-light.svg" width="100%" alt="An animated example week. Brote and the status line change day by day: Monday plenty of room, Tuesday tired, Wednesday drained as use runs ahead of the week, Thursday tired, Friday tight, Saturday and Sunday on pace. The week ends at 88 percent of the limit used. The numbers are illustrative">
  </picture>
</p>

Budgit projects your weekly use with a straight line: the pace so far, extended to the end of the week. A projection above 100 % does not mean you passed the limit. It means that at this pace you run out before the week resets, while your real use is still under 100 %. Drained and sick from the projection alone show only after 35 % of the week has passed; before that the line is too short to trust, and the mood tops out at tired. Brote's mood follows that projection.

| | Mood | Your week, projected |
| :---: | --- | --- |
| <img src="https://raw.githubusercontent.com/wiki/suraei/budgit/images/brote-state-radiante.svg" width="90" alt="Plenty of room"> | **Plenty of room** | 70 % of the limit or less |
| <img src="https://raw.githubusercontent.com/wiki/suraei/budgit/images/brote-state-contento.svg" width="90" alt="On pace"> | **On pace** | Up to 90 %, or too early to tell |
| <img src="https://raw.githubusercontent.com/wiki/suraei/budgit/images/brote-state-justo.svg" width="90" alt="Tight"> | **Tight** | Up to 100 % |
| <img src="https://raw.githubusercontent.com/wiki/suraei/budgit/images/brote-state-cansado.svg" width="90" alt="Tired"> | **Tired** | At this pace the week runs out before it resets (up to 20 % short) |
| <img src="https://raw.githubusercontent.com/wiki/suraei/budgit/images/brote-state-agotado.svg" width="90" alt="Drained"> | **Drained** | At this pace the week runs out before it resets (up to 40 % short) |
| <img src="https://raw.githubusercontent.com/wiki/suraei/budgit/images/brote-state-enfermo.svg" width="90" alt="Sick"> | **Sick** | At this pace the week runs out before it resets (over 40 % short), or 90 % of the limit already used |
| <img src="https://raw.githubusercontent.com/wiki/suraei/budgit/images/brote-state-dormido.svg" width="90" alt="Asleep"> | **Asleep** | The week or the 5-hour window is used up |

### The 5-hour window

On top of his mood, the 5-hour window shows on his face.

| | Sign | When |
| :---: | --- | --- |
| <img src="https://raw.githubusercontent.com/wiki/suraei/budgit/images/brote-overlay-sweat.svg" width="90" alt="Sweat drop"> | **Sweat** | The window is at 70 % |
| <img src="https://raw.githubusercontent.com/wiki/suraei/budgit/images/brote-overlay-steam.svg" width="90" alt="Steam"> | **Steam** | The window is at 90 % |

## Where he shows up

| Where | What you see |
| --- | --- |
| **Terminal** | Brote above the prompt, when the folder you opened has a `.budgit` or `.studio` folder directly inside it and the window has at least 15 rows. Below 15 rows, a text line and a **Notebook** button. |
| **Desktop app (Code tab)** | The status line, and `/brote` for the notebook. Brote does not draw above the prompt there. On the desktop he is the floating window. |
| **VS Code and mobile** | The status line and `/brote` for the notebook. |
| **Floating window (macOS)** | Brote in his own small window on your desktop. See below. |

### The floating window (macOS)

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/suraei/budgit/images/brote-float.gif" width="100%" alt="Brote, drawn flat, standing and moving on top of a Claude window">
</p>

He has a book he carries and a notebook panel. He follows what Claude is doing, calls you quietly when Claude needs you, and finds things to do in free time.

It ships prebuilt inside the plugin and opens by itself the next message you send in any chat after installing or updating. No new chat, no command: it copies the app and opens it with your Claude sessions. A Mac that is not at its own screen (an SSH login) is left alone. Tested on Apple chips; the Intel half is built but not yet run on an Intel Mac.

| Command | What it does |
| --- | --- |
| `/budgit-brote off` | Closes him and keeps him off for good. |
| `/budgit-brote on` | Brings him back. |
| `/budgit-brote status` | Says whether he is running. |
| `/budgit-brote uninstall` | Removes every file it wrote. |

In a terminal the same words work as `budgit brote on|off|status|stop|uninstall`. Set `BUDGIT_FLOAT_AUTO=off` in your environment to stop him opening by himself everywhere.

| Where he is | What he does |
| --- | --- |
| **Home** | Drop him in a corner and that is his home. He wanders only a little around it and comes back after every outing. |
| **Zone** | He keeps off the middle of the Claude window and its input box, and the same for terminals and editors, unless you put him there yourself. |
| **Outings** | Now and then he climbs the side of the screen, flies to a corner or hovers. They are rare, and need no new permission. |

> [!NOTE]
> **Known issue.** If you drop Brote by hand at the very moment your Mac slides to another Space, he can still run to a corner once. A live switch between two Spaces has not been run on a real Mac yet.

## Playing with him

<p align="center">
  <picture>
    <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/suraei/budgit/main/assets/brote-moves-mobile-dark.svg">
    <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/suraei/budgit/main/assets/brote-moves-mobile-light.svg">
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/suraei/budgit/main/assets/brote-moves-dark.svg">
    <img src="https://raw.githubusercontent.com/suraei/budgit/main/assets/brote-moves-light.svg" width="100%" alt="Four of Brote's moves: point at him and he waves; click him for heart eyes and a hop; drop him from high up and he sees stars; a request closes and confetti falls">
  </picture>
</p>

| | You do | He does |
| :---: | --- | --- |
| <img src="https://raw.githubusercontent.com/wiki/suraei/budgit/images/brote-hello.svg" width="90" alt="Hello"> | Point at him | Waves hello. In the terminal his eyes follow the pointer. |
| <img src="https://raw.githubusercontent.com/wiki/suraei/budgit/images/brote-poke.svg" width="90" alt="Heart poke"> | Click him | Heart eyes and a hop. |
| <img src="https://raw.githubusercontent.com/wiki/suraei/budgit/images/brote-grumpy.svg" width="90" alt="Grumpy"> | Click four times in a row | Gets grumpy. |
| <img src="https://raw.githubusercontent.com/wiki/suraei/budgit/images/brote-dizzy.svg" width="90" alt="Dizzy"> | Drag him and drop him from high up | Sees stars. |
| <img src="https://raw.githubusercontent.com/wiki/suraei/budgit/images/brote-celebrate.svg" width="90" alt="Celebrate"> | Close a request | Celebrates with confetti. |
| <img src="https://raw.githubusercontent.com/wiki/suraei/budgit/images/brote-point-at-stalled.svg" width="90" alt="Points at the notebook"> | Leave an item in progress for a week with no change | Points at the notebook. |

`/brote still` stops his animation.

## The notebook

Click Brote or type `/brote` to open it. It lists, for the project you are in:

- what is in progress, stalled items first;
- what is next;
- what waits for later.

## The status line

Under the prompt, one row sums up the same numbers:

```
budgit  ✿ 2 in progress ⁘ 5 to do ✧ 3 ideas ┊ ▰▰▱▱▱▱ 37 % · you make it
```

| Part | Meaning |
| --- | --- |
| `✿ 2 in progress` | Items in progress. |
| `⁘ 5 to do` | Items to do. |
| `✧ 3 ideas` | Ideas for later. |
| `▰▰▱▱▱▱ 37 %` | A six-cell bar of the week used. |
| `you make it` | Your week lasts to the reset. Otherwise the day and hour it runs out, such as `ends Fri 18h`. |

The line is plain text on every screen, because the host draws no colour there. `/budgit-colour-probe` shows it with colour codes once, to prove it. It shows in any folder: inside a project it is the project's, elsewhere it shows `no ledger here` and your plan limit. Run `/budgit-bar-probe` to see what your screen does with it. Chats opened before an update keep the old line until you reopen them.

## His language

Brote and the status line follow your Claude Code language, then your computer's. English and Spanish ship today. `budgit lang es` or `budgit lang en` sets it by hand, and `budgit lang auto` goes back to following Claude Code.

## Every animation

The [Brote animation bank](Brote-animation-bank) shows each animation with a preview and what makes it play.
