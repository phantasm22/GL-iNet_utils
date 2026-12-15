# Forum readout to-dos

Written by the gl-forums readout from the GL.iNet forum thread for this toolkit.
These are research notes, not a plan: Vincent decides what gets built.
Code references point at `glinet_utils.sh` on `main` (version 2026-12-15, commit b0a724d).
This branch shares no history with `main` and is never merged.

Last updated: 2026-12-15 07:50 EST (morning readout; no new posts since #149, no new PMs)
Last post read: #149
Release baseline: #145 (2026-12-13 release post, Dec 13 ~11:20 AM ET, reply to #129). Only posts after it are open items.

## Open

## Released in 2026-12-15, not announced

Pushed to `main` as release 2026-12-15 (commit b0a724d, Dec 14 23:35 EST commit, pushed ~4:11 AM ET Dec 15). No forum post yet, so #145 stays the release baseline. The build session offered to draft a short forum note for bakaran and alans12; Vincent hasn't asked for one yet.

- **bakaran PM, /tmp/.glfw.* leftovers:** released in 2026-12-15, not announced. Headless runs (page API, scheduled health check) now get an EXIT trap that runs a new `_scratch_cleanup` (~line 1528) removing that run's `/tmp/.glfw.$$` and other per-run scratch, and `rh_check` (~line 28382) now calls `_stale_session_sweep` first to clear folders left by earlier runs. Changelog: about 4 MB over five days on a Beryl AX before the fix. Test: `scratch_cleanup`.
- **Near #142 alans12, Admin Panel tab click:** released in 2026-12-15, not announced. A tab clicked while Apply or Send Test is still running now shows as chosen and opens when the action finishes, and the action's result message stays up (`pickTab` / `afterBusy`, page code ~line 14858). Test: `webui_tab_during_action`. The exact greyed-out view in #142 still wasn't reproduced.

## #147 - gfondeur: Celsius or Fahrenheit choice - NEW

- **Request (#147, Dec 13 12:39 PM ET):** thanks for the toolkit, and asks for a choice between Celsius and Fahrenheit. Temperatures show in °C only today. It's also a thank-you post to like.
- **Status:** still open. A reply draft (A) was offered in the Dec 13 bedtime readout; Vincent said "not yet" (Dec 13 9:51 PM ET), so it's on hold. #148 (Vincent, 1:01 PM ET) answered #144 but not #147.
- **Where °C is shown (b0a724d):** `hw_temp_text` ~line 3315; fan menu ~line 7559 and setpoint prompts ~lines 7640-7697; Admin Panel fan rows and fields ~lines 25174-25202; Router Health threshold label ~line 24849. The CPU stress test's `get_temp` (~line 22316) already shows both °C and °F.
- **Options:**
  1. A display-only temperature unit setting in the glutils uci config with one shared `fmt_temp` helper; values, setpoints and thresholds stay in °C.
  2. Show both units everywhere with no setting; may break column widths.
  3. Full unit support, including converted setpoint and threshold input; most test work.
- **Recommendation from the readout:** option 1.

## PM - bakaran: /tmp/.glfw.* folders pile up (Router Health) - RELEASED IN 2026-12-15, NOT ANNOUNCED

- **Source:** PM from bakaran, Dec 13 (also a GitHub issue on the community repo). Flint 4 (GL-BE14000). Vincent already answered the PM; this is for the backlog. bakaran says they found a likely root cause in the source; their analysis hasn't been read here, so compare it with the notes below.
- **Status (Dec 15):** released in 2026-12-15, not announced; see Released above. The release took option 2 plus the sweep from option 3. Notes below are the original research (line numbers from b6ddde9).
- **What the code shows (b6ddde9), likely cause:**
  - `FW_TMP` defaults to `/tmp/.glfw.$$` (~line 19832), a folder named after the process id.
  - A scheduled health check runs as `glinet_utils --health-check` (dispatch ~line 30159), which is a headless run. Headless runs set no EXIT trap (~lines 1586-1590), so `_session_cleanup` (~line 1524, which removes `/tmp/.glfw.$$` at ~line 1542) never runs for them.
  - `rh_check` (~line 28362) starts `rh_updates` when the last update check is an hour old (~line 28377). `rh_updates` (~line 27629) creates `FW_TMP` and fills it with the firmware catalogue, the products list and the at-risk scan files.
  - `_stale_session_sweep` (~line 1516) would remove a folder whose process is gone, but it only runs at an interactive start (~line 30260) or from the page's sweep action (~line 27134), never from the scheduled check.
  - So each hourly update check likely leaves one folder that stays until reboot (/tmp is RAM) or the next interactive start. Unconfirmed: the size of each folder, and whether other headless `--api` runs that touch Firmware Update leave one too.
- **Fix options:**
  1. Remove the check's own folder when it ends: in the `--health-check` case (~line 30159), run `rm -rf /tmp/.glfw."$$"` after `rh_check` and keep its exit code. Smallest change.
  2. Give every headless run an EXIT trap that removes its per-process scratch (`/tmp/.glfw.$$` and the other `$$` files `_session_cleanup` lists), without the terminal restore. Covers `--api` runs too. (Recommended.)
  3. Have the health check use one fixed folder under `$(_rh_run)` (for example `$(_rh_run)/fw`), reused each hour, the way the page's release notes action already uses `/tmp/glutils/fw` (~line 25840). Could pair with calling `_stale_session_sweep` at the start of `rh_check` to clear folders already left behind.

## PM - bakaran: German language support (offers to help translate) - NEW

- **Source:** PM from bakaran, Dec 13 (also a GitHub issue on the community repo). bakaran offers to help with a German translation.
- **How text is held today (b6ddde9, unchanged in b0a724d):** there's no string table or translation layer. Every message is English written inline: about 800 `print_info` / `print_success` / `print_warning` / `print_error` calls (helpers ~line 1212), over 2,000 `printf` lines, the Admin Panel's `ws_field` labels and `ws_msg` texts (~line 23901), and the page code embedded as a heredoc (~line 16294; page html `lang="en"` ~line 13391). GL's own pages keep their text in `/www/i18n/*.<lang>.json`, which the script already reads for menu names (~line 27892).
- **What a translation layer would take:** a lookup helper (for example `_t KEY` returning text from a per-language file, falling back to English), a language setting in the glutils uci config (or follow GL's own language, unconfirmed where GL stores it), and moving each string behind a key. Column widths and menu alignment would need checks since German text runs longer.
- **Options:**
  1. Start with the Admin Panel only (field labels, messages and page text), with language files that translators like bakaran can fill in. Smallest useful step. (Recommended if Vincent wants it.)
  2. Full toolkit, terminal menus included: a large refactor of thousands of strings, and every new feature then needs keys.
  3. Keep English only for now and say so on the community issue.

## #128 - Bartman: ttyd won't install on Flint 4 4.11 beta 7 - WAITING ON POSTER

- **Problem (before the baseline, still open):** ttyd wouldn't install because of firmware package conflicts.
- **Status:** Couldn't reproduce here. The release post (#145) asked Bartman for the exact error and his `apk info` output. No answer yet.

---

## Done

- **#149 fregatte (Dec 14 1:10 AM ET):** thanked Vincent for #148 and offered to beta test on the Mudi 7. No reply needed since #148 already said he may DM them. A thank-you to like.
- **#145 release post for 2026-12-13:** posted Dec 13 ~11:20 AM ET as a reply to #129. It announces the fixes for #132 and #133/#140, adds Mesh Guest and IoT, asks Pro4TLZZ for his firmware and asks Bartman for the ttyd error.
- **#146 Pro4TLZZ:** on 4.11.0 beta7 too and will test soon, which answers the #134 firmware question. No reply needed.
- **#144 fregatte:** PCIe ASPM policy control (Mudi 7 and others). Vincent answered in #148: it's in the backlog and he may DM fregatte for logs. Next big feature is Lock Down mode.

## Shipped in 2026-12-13 (announced in #145)

- **#132 alans12, Firmware Update read failed after a successful flash (Flint 2):** whether a flash took is now judged by version and build number, and a Last Update wrongly marked failed is checked again.
- **Build date ordering:** with the same version, the build date decides which build is newer, so a nightly or beta isn't called older.
- **#140 alans12 (folds in #133), Router Health only showed after a page refresh:** the Admin Panel now reloads once by itself after a toolkit update or any change to GL's menu.
- **Newest copy fix:** with a newer copy beside an older installed one, the page runs the newer copy (the "Unknown screen" side of #133).
- **Install question at startup:** it now knows which copy is installed, and replacing a newer one defaults to No.
- **Mesh Guest and IoT:** new screen (Network and VPN Tools, option 5) with Restore Mesh Link.

---

## Ideas and historical context (before #145)

- **#142 / #143 alans12 (MT6000, 4.11.4): test button on Router Health Notification Events.** Kept as an idea. The greyed-out rows in #142 cleared after changing pages (#143). A related Admin Panel bug (tab click during Apply or Send Test ignored and status blanked) was released in 2026-12-15, not announced; the exact greyed-out view wasn't reproduced. The morning draft was never posted and was closed as superseded by #145. Options if wanted: (1) a Send Test per event on the Notification Events tab (`_ws_health_events` ~line 25070) through `rh_push` (~line 28691), showing sent or held (recommended); (2) one synthetic event through the whole checker path; (3) a note pointing to Send Test Notification.
- **#134 Pro4TLZZ: Ethernet Port page in Access Point mode (Flint 4 SFP+ as LAN).** Tested fine on Vincent's Flint 4 beta7, and Pro4TLZZ is on beta7 too (#146). Possible tidy-up: update the comment above `_aps_pages` (~line 27900) that calls a role change on an access point untested.
- **#106** cpu-link exclusion hid the WAN port on a Flint 2: likely fixed by the 2026-10-22 release.
- **#123 / #124** fregatte: firmware update didn't take on Mudi 7; the 2026-12-11 release adds experimental A/B updater support.
- **#127** Tailor: asked for a purge of GL cloud components (GoodCloud, AstroWarp); not started.
- **#128** Bartman: see Open above.
