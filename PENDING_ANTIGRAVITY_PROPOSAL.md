# QA Gate MT-151 Verification Report (`bl-151`)

- **Ticket:** `bl-151` (`MT-151`) — Eliminate `DELETE_FAILED_INTERNAL_ERROR` Deploy Log Noise via `pm list packages` Pre-Check Before Legacy `com.barricadegamequest.mr` Uninstall
- **Files Modified:**
  - `scripts/deploy-quests.ps1`
  - `docs/project-state.json`
- **Verification Results (`QA Gate MT-151` — `3/3 PASS`):**
  1. `MT151-T1`: PowerShell AST parser (`[System.Management.Automation.Language.Parser]::ParseFile`) passed with `0` syntax errors.
  2. `MT151-T2`: Dry-run mock ADB verification when `com.barricadegamequest.mr` is absent (and when only a substring neighbor package exists) emitted `0` legacy uninstall log lines and `0` `DELETE_FAILED_INTERNAL_ERROR` strings, proceeding directly to `Installing com.dyip16.boardtodeathmr (keeping saved room/leaderboard data)...`.
  3. `MT151-T3`: Dry-run mock ADB verification when `package:com.barricadegamequest.mr` is present detected and uninstalled the legacy package cleanly before installing `com.dyip16.boardtodeathmr`.
