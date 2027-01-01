<img src="assets/banner.svg" alt="GitBuddy — A local Git UI that explains what it runs." width="100%">

<br>

GitBuddy is a beginner-friendly local Git web app designed around plain-English actions, safe undo confirmations, and a live command log so you learn real Git while you work.

> **Status:** What is pushed right now is a **single-file interactive UI prototype** ([`gitbuddy-prototype.html`](gitbuddy-prototype.html)) running on simulated data. The full local web app with a split frontend/backend and real `git` execution is in progress.

![GitBuddy workspace showing changed files, visual diff, inline error banner, and live command log](assets/workspace.jpg)

## What it focuses on

- **Visual staging & diffs** — Check files to include in your next commit and read line-by-line changes without memorizing flags.
- **Live command log** — Every click shows the exact `git` command it ran with a short, factual note.
- **Safe undo** — Undo your last commit (`git reset --soft HEAD~1`) or discard edits only after a clear confirmation showing what stays untouched.
- **Plain-English remote sync** — Clone, pull, and push with clear status counts and actionable fixes when a push is rejected.

## Screens

| Home & Repositories | History & Branches |
| --- | --- |
| ![Home screen](assets/home.jpg) | ![History and branches](assets/history.png) |

| Safety Net Modal | Settings |
| --- | --- |
| ![Undo confirmation modal](assets/undo-modal.jpg) | ![Settings screen](assets/settings.png) |

## Try the prototype

Open [`gitbuddy-prototype.html`](gitbuddy-prototype.html) directly in any browser—no install, no server, and all Git actions are simulated safely in memory.

**Up next:** Wiring these screens to a local Node.js backend that runs real `git` commands on your machine, plus plain-English fixes for common errors (`non-fast-forward`, `GH007`, detached HEAD).

---

Built by [Rheyniel Santos](https://github.com/Mefzix) with Google Antigravity.
