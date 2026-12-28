<div align="center">

# anydesk-reset

**Reset your AnyDesk ID cleanly — a Windows utility with backup/restore support.**

![PowerShell](https://img.shields.io/badge/-PowerShell-5391FE?logo=powershell&logoColor=white)

<!-- tbj:badges:start · managed by thebooleanjulian-brand — edits inside are overwritten -->
[![License](https://img.shields.io/badge/license-AGPLv3%20%2F%20Commercial-00E5FF)](LICENSE)
[![thebooleanjulian.dev](https://img.shields.io/badge/by-thebooleanjulian.dev-05060D)](https://thebooleanjulian.dev)
<!-- tbj:badges:end -->

![anydesk-reset](assets/hero.png)

</div>

---

## What it does

AnyDesk ties its client identity to locally stored configuration files. This utility wipes that identity so AnyDesk generates a fresh ID on next launch — useful when a machine's ID needs to be rotated or when troubleshooting connection issues. It ships as a console flow (`.bat` + `.ps1`) and an optional WinForms GUI, both built on a shared PowerShell module, with a backup/restore flow so the original config can be recovered if needed.

## Features

- Resets the local AnyDesk ID by clearing relevant config/data files
- Backup step preserves the existing AnyDesk config before wiping
- Restore step lets you roll back to any previous backup
- Console flow — run the batch file, follow the prompts
- Optional lightweight GUI — buttons for Full Reset / Backup Only / Restore Selected, with a live log
- Works on Windows with no external dependencies

## Screenshots

![anydesk-reset GUI](assets/hero2.png)

## Tech Stack

| Layer | Choice |
|---|---|
| Script | PowerShell + Batch |
| GUI | Windows Forms (WinForms) |
| Platform | Windows |

## Quick Start

1. Close AnyDesk completely (check the system tray).
2. Double-click **`AnyDesk Reset.bat`** and accept the UAC prompt — this opens the GUI and is the recommended way to run it.
   - Prefer a console/scriptable flow instead? Run **`AnyDesk Reset (Console).bat`** and accept the UAC prompt.
3. Follow the prompts (console) or click the buttons (GUI) to back up, reset, or restore your AnyDesk config.
4. Relaunch AnyDesk — a new ID will be assigned.

> **Note:** A Full Reset preserves your address book (and any locally-set unattended-access password), but it does **not** preserve your AnyDesk account login session. A fresh ID invalidates the old session's auth token on AnyDesk's relay servers no matter what's backed up locally, so you'll need to re-enter your AnyDesk account password to log back in after a reset.

## Project Structure

```
anydesk-reset/
|-- AnyDesk Reset.bat             # Run this - GUI entry point (recommended)
|-- AnyDesk Reset (Console).bat   # Console entry point, for scripting/no-GUI use
`-- scripts/
    |-- anydesk-reset-gui.ps1     # WinForms GUI front end
    |-- anydesk-reset.ps1         # Console front end
    `-- AnyDeskReset.Core.psm1    # Shared backup/reset/restore logic used by both front ends
```

## Status

- [x] Reset flow working
- [x] Backup/restore UI
- [x] Lightweight GUI (WinForms) alongside the console flow

## Future Roadmap

- [ ] Silent/unattended mode flag (e.g. `-Silent`) for scripted/scheduled runs
- [ ] Auto-detect AnyDesk install path across versions (user vs. system install, portable/custom-branded clients)
- [ ] CLI arguments to trigger reset/backup/restore directly, bypassing the interactive prompts
- [ ] Action logging to a local log file for auditing what was backed up/reset/restored and when
- [ ] Checksum/integrity check on backups before allowing a restore
- [ ] Option to stop/restart the AnyDesk service automatically instead of relying on the user to close it manually
- [ ] Scheduled ID rotation via Task Scheduler integration
- [ ] System tray icon / notification when a scheduled reset runs in the background

## Changelog

Versioning follows `MAJOR.MINOR` based on commit significance — major for core functionality, minor for additive/non-breaking changes like docs.

| Version | Date | Change |
|---|---|---|
| v1.2 | 2026-07-24 | Added a WinForms GUI front end; extracted shared logic into `AnyDeskReset.Core.psm1` |
| v1.1 | 2026-07-18 | Added README documentation |
| v1.0 | 2026-07-02 | Initial release: AnyDesk reset utility with backup and restore UI, shipped as `.bat` + `.ps1` |

<!-- tbj:license:start · managed by tbj-brand — edits inside are overwritten -->
## License

This project is dual licensed.

- **Community Edition** — [GNU Affero General Public License v3 (AGPLv3)](LICENSE). Free to use, modify, and self-host. If you distribute a modified version or run it as a network service, you must make the corresponding source available.
- **Commercial License** — for organisations that want to embed, modify, or distribute this software without AGPLv3's obligations. See [COMMERCIAL-LICENSE.md](COMMERCIAL-LICENSE.md).
<!-- tbj:license:end -->

<!-- tbj:footer:start · managed by thebooleanjulian-brand — edits inside are overwritten -->
---

<div align="center">
<sub>Built by <a href="https://github.com/TheBooleanJulian">@TheBooleanJulian</a> · <a href="https://thebooleanjulian.dev">thebooleanjulian.dev</a></sub>
</div>
<!-- tbj:footer:end -->
