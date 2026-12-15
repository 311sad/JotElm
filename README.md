# JotElm

Find notes by date, see what’s next on a project, and track habits with a sticker calendar. JotElm runs inside Obsidian and works with your existing folders.

[Download](https://github.com/ShaneYa0/JotElm/releases/latest) · [Install](#install) · [Sticker calendar](#check-in-with-stickers) · [Folder protection](#folder-protection) · [简体中文](./README.zh-CN.md)

**Obsidian desktop 1.8.7+** · English and Simplified Chinese · Works offline · [MIT license](./LICENSE)

![The Notes report shows a year of activity, monthly note counts, and word counts by folder using sample data.](./images/notes-en.png)

## Install

1. Download `main.js`, `manifest.json`, and `styles.css` from the same [GitHub release](https://github.com/ShaneYa0/JotElm/releases/latest).
2. In your vault, create `.obsidian/plugins/roadmap-journal/` and put all three files directly inside it. The folder name must match the plugin ID, `roadmap-journal`.
3. Restart Obsidian and enable **JotElm** under **Settings → Community plugins**.
4. Open **JotElm reports** in the left sidebar, or run **Open JotElm reports** from the command palette.

JotElm follows Obsidian’s language by default. To switch manually, open **Settings → JotElm → Language** and choose **English** or **简体中文**.

**When updating, keep `data.json`.** It holds your goals, schedules, and check-in history. Replace only the three release files.

## Find a note

Remember *when* you wrote it? Open **JotElm reports → Notes** and click a green square on the heatmap. Select a note from that day to open it.

Remember *where* you saved it? Click a folder in the file explorer. The middle pane lets you search titles, text, and tags while keeping the current note open. Switch between **Cards** and **Compact** to see previews or fit more titles on screen.

**Word distribution** groups notes by top-level folder. Choose **Parent folder** to see subfolders separately, or **By type** to use the `type` property. Counts reflect the current text of each note, grouped by its creation date. Later edits can change the totals for earlier months.

## Track a project

Open **Projects** and click **+** to create a project in a folder you choose. To include an existing note, add `type: project` to its properties. The other fields are optional.

```yaml
---
type: project
created: 2026-12-01
status: in progress
next: Select 12 photos for the first draft
---
```

When you finish, set `status: completed` for the status chart. Add `completed: 2026-12-14` with the actual finish date so the project also appears in the completion trend.

## Check in with stickers

Open **Check-ins → Manage goals → New goal**. Pick a sticker and choose **Weekly** for fixed weekdays or **Cycle** for a repeating pattern. For two training days followed by one rest day, set **Active** to 2 and **Rest** to 1. The cycle carries over into the next week. Rest days don’t count as missed check-ins.

![A month of habit stickers and the sidebar checklist for today, shown with sample data.](./images/habits-en.png)

| Action | How it works |
| --- | --- |
| Check in or undo a check-in | Click a sticker to toggle between gray (planned) and color (completed). |
| Reschedule one occurrence | Drag it to another day or right-click and choose **Move to date…** to change months. The repeating schedule stays in place. |
| Move a check-in from today to yesterday | Drag today’s colored sticker onto yesterday’s gray sticker for the same goal. Yesterday lights up and today returns to gray. |
| Skip a day | Right-click a sticker and choose **Delete this occurrence** to remove that day’s plan and check-in. |

To reverse a move or deletion, click **Undo** in the notification within **9 seconds**. Completed check-ins cannot move into the future or overwrite another completion.

## Capture and edit

- Press `Ctrl/Cmd + Shift + J` for **Quick capture**. Type a thought or paste a screenshot. Press `Enter` to save to today’s journal or `Shift + Enter` for a new line.
- Use `Ctrl/Cmd + Alt + J` for a floating capture window. JotElm registers this shortcut system-wide through Electron. If it’s taken, run **Open floating quick capture** from the command palette.
- **Review captures and projects** lets you revisit a capture, quote it in a project or question, or turn it into a note linked to the original.
- Run **Customize formatting toolbar and More menu** to reorder buttons or pin Obsidian commands above the editor. Hide the toolbar in **Settings → JotElm**.

## Where your data lives

JotElm works without an account or network connection and sends no telemetry. Reports read Markdown files and their properties in your vault.

| Data | Location |
| --- | --- |
| Quick captures | `Journal/YYYY-MM-DD.md` under `## Quick captures`. JotElm also recognizes an existing `日记` folder and `## 随手记` heading. |
| Optional templates | `Templates/Journal template.md` and `Templates/Project template.md`. Chinese templates are also supported. |
| Selected, pasted, or dropped attachments | Copied to your vault’s configured attachment location. |
| Goals and check-ins | `.obsidian/plugins/roadmap-journal/data.json`. A summary goes into a daily note only when you choose to write it there. |
| Drafts, language, and toolbar preferences | Obsidian’s local storage for this vault on this device. |

## Folder protection

Right-click a folder to choose one of two options. Encryption is opt-in.

- **Set access password** helps prevent casual viewing on this device. The files remain readable in other apps, Obsidian search, and other plugins.
- **Encrypt folder** is experimental. It encrypts files and attachments that Obsidian recognizes in the folder and its subfolders. File names and folder structure remain visible.

> [!WARNING]
> Test encryption, editing, locking, and decryption in a spare vault first. Back up the entire folder separately and pause sync before conversion. Keep both your password and `JotElm.folderkey`. Losing either can prevent recovery. Back up again after changing the password. Choose **Remove encryption permanently** before disabling or uninstalling JotElm.

JotElm wraps selected Obsidian Vault methods. Other plugins may read unlocked content. Encryption excludes hidden files, attachments stored elsewhere, caches, previous versions, and sync history. Files written by external apps can remain unencrypted until the next unlock.

Avoid editing encrypted files directly. If conversion stops, keep the key and all temporary files, then unlock again to check recovery. You can still open legacy `.jotelm` private spaces.

## Development and support

Obsidian loads `main.js` directly. No build step is required. Run `node --check main.js` to check syntax.

When [reporting a bug](https://github.com/ShaneYa0/JotElm/issues), include your Obsidian and JotElm versions, steps to reproduce the problem, and a small example with no private notes or credentials.

[MIT](./LICENSE) © ShaneYa0
