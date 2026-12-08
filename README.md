# WF Companion

An unofficial desktop companion for **Warframe** (Windows 10/11): your tradeable inventory with warframe.market prices, listings and status, a relic reward overlay, relic and ducat tools, mastery planning, and worldstate alerts with Discord/Telegram notifications.

**[Download the latest version](https://github.com/novicetinkerer/wf-companion-releases/releases/latest)** · [Website](https://novicetinkerer.github.io/wf-companion-releases/)

> [!CAUTION]
> **Ban risk.** Inventory scans open the game process **read-only** (no writing, no injection) to read your account data. Similar tools are widely used, but no third-party tool that opens the game process can be guaranteed safe from anti-cheat or Digital Extremes' rules. Turn on **Safe mode** (first-run setup or Settings) to never touch the game process; everything except inventory scans keeps working.

## Features

- **Inventory**: prime & weapon parts, mods, arcanes and relics with average price, lowest sell / highest buy and your own listings; post and edit warframe.market orders from any item.
- **Relic reward overlay**: prices, ducats, owned parts (owned / needed for the set) and ★ wanted parts under each reward card.
- **Relics**: Radiant prices and run values, refine advice, Void Trace fodder, era filters, wanted-part highlights.
- **Wanted**: mark the prime parts you're after; relics that drop them are highlighted everywhere.
- **Mastery**: MR progress bar and "Next to master": what you can rank up, build now, craft, or get from relics you own.
- **Ducanator, Arcane Dissolution, Tracker** (currencies, Void Traces, relics opened per day), **Market** browser.
- **Alerts**: fissures, open-world cycles, Circuit, Baro, sorties; desktop, Discord and Telegram notifications; whisper notifications.
- Low RAM while you play: the window can close itself when Warframe starts; the tray app stays at ~15 MB.

## Install

1. Download `WF.Companion_<version>_x64-setup.exe` from the [latest release](https://github.com/novicetinkerer/wf-companion-releases/releases/latest) and run it.
2. Windows SmartScreen may warn because the installer isn't code-signed: **More info → Run anyway**.
3. The app updates itself: when a new version is out it asks you, and installs only when you're not playing.

### If Windows Security blocks it

- **Controlled folder access** (Windows Security → Virus & threat protection → Ransomware protection) protects your Documents folder, where WF Companion keeps your data, and blocks unknown apps from writing there. If it's on, the install or update can fail ("error writing to file"), or the app shows **Can't save your data**. Fix: Ransomware protection → **Allow an app through Controlled folder access** → add `%LOCALAPPDATA%\WF Companion\wf-companion.exe` (and the installer, if it was blocked). The app's banner has a button that opens this page.
- **Virus & threat protection**: if the installer or the app was removed or blocked, open Windows Security → Virus & threat protection → **Protection history**, pick the WF Companion entry and choose **Allow on device**, then run the installer again. Apps that read game memory and aren't code-signed are sometimes flagged by mistake.
- **"Error writing to file" with nothing blocked**: WF Companion is probably still running. Quit it from the tray icon (or Task Manager → Details → `wf-companion.exe`) and run the installer again. Don't run WF Companion as administrator: a normal installer can't close or replace an administrator copy.

Requirements for the relic overlay: Warframe in **Borderless Windowed**, and the **English (United States)** language pack (Windows text recognition). Settings → Relic overlay → *Check requirements* tests both.

## What it reads

| Feature | How | Touches the game process? |
|---|---|---|
| Inventory scan | Read-only memory read of your account data | Yes, read-only, a few seconds per scan (off in Safe mode) |
| Relic overlay | Screenshot of the game window + Windows OCR | No |
| Mission state, trades, whispers | Reads `EE.log` as a file | No |
| Prices, listings, status | warframe.market API | No |
| Alerts | Digital Extremes' public worldstate | No |

## License

© 2026 novicetinkerer. Free for personal use; all rights reserved (see [LICENSE](LICENSE)). Please share this page rather than the installer. Versions 0.9.0–0.10.0 were published under the GPL-3.0 and their source code stays attached to those releases.

Not affiliated with Digital Extremes or warframe.market. Warframe and its content are trademarks of Digital Extremes Ltd. Data: warframe.market, Digital Extremes public export, WFCD, warframe-public-export-plus, drops.warframestat.us.
