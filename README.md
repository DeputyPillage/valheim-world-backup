<div align="center">

<a href="https://deputypillage.github.io/valheim-world-backup/"><img src="assets/hero.svg" alt="Valheim World Backup banner" width="880"></a>

# Valheim World Backup

**Keep multiple versions, restore worlds and schedule backups in one offline panel.**

[![Version](https://img.shields.io/badge/version-1.0.0-8b5cf6?style=for-the-badge)](https://deputypillage.github.io/valheim-world-backup/)  
[![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11-0078d4?style=for-the-badge&logo=windows)](https://deputypillage.github.io/valheim-world-backup/)  
[![License](https://img.shields.io/badge/license-MIT-16a34a?style=for-the-badge)](LICENSE)  

[![⬇️ Download latest build](https://img.shields.io/badge/%E2%AC%87%20DOWNLOAD-LATEST%20BUILD-db2777?style=for-the-badge&logo=github&logoColor=white&labelColor=18171f)](https://deputypillage.github.io/valheim-world-backup/)

*Free · offline · Windows 10/11 — no account, no telemetry.*

*The archive ships with a short access code, shown on the download page — the hosting provider requires it to serve the file.*

💡 **Good to know:** saves your setup between launches, so the next session starts where you left off.

</div>

---

## 📖 Why You Need This

Valheim World Backup covers the everyday grind of Valheim on your own files, without touching core game data and without an internet connection.


### ⚡ Key Features

| Feature | What it does |
|---|---|
| **Keep multiple versions** | Every change in Keep multiple versions lands in a plain local file the moment you save, and the panel drops a .bak copy of the previous version first, so one bad edit is always one click from being undone. |
| **Restore worlds** | Type a value into restore worlds, press Enter, and it is on disk; the undo buffer keeps the last 20 edits, so a fat-fingered number never costs a session. |
| **Schedule backups** | Each schedule backups line stores the value plus a short note, turning raw Valheim numbers into something you can still make sense of a month later. |
| **Resource counters** | The Resource counters table reopens with your last session already filled in — values live in a folder next to the app, so moving to another PC is a plain copy-paste. |
| **Base checklist** | Mark entries done or pending in Base checklist with a checkbox; the Valheim list counts both sides and shows the ratio at the top of the screen at a glance. |
| **Crafting queue** | The Crafting queue file is plain JSON: readable, hand-editable, diffable in git, and openable by any tool you already trust, not locked to this panel. |

## 📥 Download & Installation

1. **Download** the archive using the button at the top of this page.
2. **Extract** it with WinRAR or 7-Zip using the access code shown on the download page.
3. **Launch** the tool and point it at your game folder — it only writes where you choose.
4. **Run as Administrator only if** that folder is protected (e.g. inside Program Files); otherwise the normal start is enough.

That is the whole flow - no second launcher, no background agent, no follow-up download.

## ❓ FAQ

<details>
<summary><b>Is this safe to use?</b></summary>

Yes. The tool works only with your local files: no code injection, no connection to game servers, nothing leaves your PC. It is the same kind of utility as a save editor or a config manager.
</details>

<details>
<summary><b>Does it work with Steam, Epic and GOG copies of Valheim?</b></summary>

Yes. The tool looks for the Valheim folder wherever your launcher put it, so Steam, Epic and GOG installs are handled the same way; if the auto-detected path is wrong, point it at the folder yourself.
</details>

<details>
<summary><b>Why does Windows Defender flag the download?</b></summary>

New unsigned tools that edit local files are often flagged by heuristic engines as a false positive: the warning is about the missing signature, not about a virus. Add the folder to Defender exclusions if it keeps removing the file.
</details>

<details>
<summary><b>Does it need an internet connection?</b></summary>

No. Every feature works offline — the tool only reads and writes files on your own machine.
</details>

## 🛠️ System Requirements

- **OS** — Windows 10 (1903+) or Windows 11, 64-bit
- **RAM** — 2 GB
- **Storage** — install into a user-writable folder (not Program Files)
- **Permissions** — admin only if you point the tool at a protected game folder

<div align="center">

<i>© 2026 Valheim World Backup · Not affiliated with the game's publisher or developer. · Free offline desktop utility, shipped as-is.</i>

</div>
