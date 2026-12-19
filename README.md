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

To change the buttons above the editor, run **Customize formatting toolbar and More menu**. You can reorder buttons, pin Obsidian commands, or hide the toolbar in **Settings → JotElm**.

**Word distribution** groups notes by top-level folder. Choose **Parent folder** to see subfolders separately, or **By type** to use the `type` property. Counts reflect the current text of each note, grouped by its creation date. Later edits can change the totals for earlier months.

## Resume a project

Open **JotElm reports → Projects**. Search by project, folder or next step, or filter by status. Select a project to see its next step, timeline and related material.

Open **Projects** and click **+** to create a project in a folder you choose. To include an existing note, add `type: project` to its properties. The other fields are optional.

```yaml
---
type: project
created: 2026-12-01
status: in progress
next: Select 12 photos for the first draft
---
```

- **Resume project** opens the last Markdown note you visited from this workspace at its saved line. If that note is unavailable, it opens the latest progress entry or the project page.
- **Log progress** appends a timestamped entry under `## Progress and decisions` or `## 进展与决定`. Click an entry to jump to it. Use the pencil to edit the next step and the status menu to pause or finish a project.
- **Related material** collects notes and questions that link to or from the project, their open tasks, and attachments referenced by the project or notes that link back to it. Add `[[Project name]]` to a note anywhere in the vault to connect it. Locked files stay hidden.

## Check in with stickers

Open **Check-ins → Manage goals → New goal**. Pick a sticker and choose **Weekly** for fixed weekdays or **Cycle** for a repeating pattern. For two training days followed by one rest day, set **Active** to 2 and **Rest** to 1. The cycle carries over into the next week. Rest days don’t count as missed check-ins.

In the goal editor, choose **Change** to try Classic, Porcelain, or Postage stickers. **Upload** accepts PNG, JPEG, and WebP images up to 8 MB and 16 megapixels. JotElm saves a 96 × 96 copy with the goal.

| Action | How it works |
| --- | --- |
| Check in or undo a check-in | Click a sticker to toggle between gray (planned) and color (completed). |
| Review one day | Click the date number on the calendar. You can check off goals, open sticker entries, or write a summary to that day’s note. |
| Record a workout or a new word | Double-click a sticker, add text, images, or links to notes, then select **Save**. This works on gray stickers too. |
| Find a past entry | Open **Check-ins → Sticker journal**. Filter by goal or search by date, goal name, or text. |
| Reschedule one occurrence | Drag it to another day or right-click and choose **Move to date…** to change months. The repeating schedule stays in place. |
| Move a check-in from today to yesterday | Drag today’s colored sticker onto yesterday’s gray sticker for the same goal. Yesterday lights up and today returns to gray. |
| Skip a day | Right-click a sticker and choose **Delete this occurrence** to remove that day’s plan and check-in. |

To reverse a move or deletion, click **Undo** in the notification within **9 seconds**. Completed check-ins cannot move into the future or overwrite another completion.

A dot marks a sticker with an entry. Toggling a check-in keeps its entry. Moving the sticker takes its entry along, and JotElm blocks the move if both dates have entries. Deleting an occurrence removes its entry after confirmation. Linked notes and images stay in the vault.

### Review a habit

In **Check-ins → Review**, choose a goal and a year or browse the last 52 weeks. In **Habit activity**, green squares mark check-ins and dots mark journal entries. Select a scheduled day or a dot to read or edit the entry without changing the check-in. Rest days leave the streak and completion rate unchanged. **Detailed stats** opens the trend charts and custom date ranges.

Each goal unlocks **Classic, Gloss, Silver, Gold, and Anniversary** finishes at **1, 7, 30, 100, and 365** total check-ins. Past check-ins count, and a break won’t take away a finish. Select a sticker in **Sticker collection** to choose a finish for that goal or automatically use the latest one.

## Where your data lives

JotElm works without an account or network connection and sends no telemetry. Reports read Markdown files and their properties in your vault.

| Data | Location |
| --- | --- |
| Daily summaries | `Journal/YYYY-MM-DD.md` or `日记/YYYY-MM-DD.md`. Writing a summary again updates the check-in section for that date. |
| Optional templates | `Templates/Journal template.md` and `Templates/Project template.md`. Chinese templates are also supported. |
| Goals and check-ins | `.obsidian/plugins/roadmap-journal/data.json`. A summary goes into a daily note only when you choose to write it there. |
| Sticker entries | Entry text, file paths, and custom sticker thumbnails are stored unencrypted in the same `data.json`. When you save an entry, new photos go to the vault’s attachment location. Existing vault images and notes are linked in place. |
| Language, toolbar preferences and project positions | Obsidian’s local storage for this vault on this device. Resume positions contain file paths and line numbers. |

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
