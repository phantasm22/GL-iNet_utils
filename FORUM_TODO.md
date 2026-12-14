# Forum readout to-dos

Written by the gl-forums readout from the GL.iNet forum thread for this toolkit.
These are research notes, not a plan: Vincent decides what gets built.
Code references point at `glinet_utils.sh` on `main` (version 2026-12-13, commit b6ddde9).
This branch shares no history with `main` and is never merged.

Last updated: 2026-12-13 21:50 EST (bedtime readout)
Last post read: #148
Release baseline: #145 (2026-12-13 release post, Dec 13 ~11:20 AM ET, reply to #129). Only posts after it are open items.

## Open

## #147 - gfondeur: Celsius or Fahrenheit choice - NEW

- **Request (#147, Dec 13 12:39 PM ET):** thanks for the toolkit, and asks for a choice between Celsius and Fahrenheit. Temperatures show in °C only today. It's also a thank-you post to like.
- **Status:** a reply draft (A) was offered in the Dec 13 bedtime readout and waits on Vincent. #148 (Vincent, 1:01 PM ET) answered #144 but not #147.
- **Where °C is shown (b6ddde9):** `hw_temp_text` ~line 3304; fan menu ~line 7548 and setpoint prompts ~lines 7629-7686; Admin Panel fan rows and fields ~lines 25155-25183; Router Health threshold label ~line 24830. The CPU stress test's `get_temp` (~line 22296) already shows both °C and °F.
- **Options:**
  1. A display-only temperature unit setting in the glutils uci config with one shared `fmt_temp` helper; values, setpoints and thresholds stay in °C.
  2. Show both units everywhere with no setting; may break column widths.
  3. Full unit support, including converted setpoint and threshold input; most test work.
- **Recommendation from the readout:** option 1.

## #128 - Bartman: ttyd won't install on Flint 4 4.11 beta 7 - WAITING ON POSTER

- **Problem (before the baseline, still open):** ttyd wouldn't install because of firmware package conflicts.
- **Status:** Couldn't reproduce here. The release post (#145) asked Bartman for the exact error and his `apk info` output. No answer yet.

---

## Done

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

- **#142 / #143 alans12 (MT6000, 4.11.4): test button on Router Health Notification Events.** Kept as an idea. The greyed-out rows in #142 cleared after changing pages (#143). The morning draft was never posted and was closed as superseded by #145. Options if wanted: (1) a Send Test per event on the Notification Events tab (`_ws_health_events` ~line 25051) through `rh_push` (~line 28671), showing sent or held (recommended); (2) one synthetic event through the whole checker path; (3) a note pointing to Send Test Notification.
- **#134 Pro4TLZZ: Ethernet Port page in Access Point mode (Flint 4 SFP+ as LAN).** Tested fine on Vincent's Flint 4 beta7, and Pro4TLZZ is on beta7 too (#146). Possible tidy-up: update the comment above `_aps_pages` (~line 27881) that calls a role change on an access point untested.
- **#106** cpu-link exclusion hid the WAN port on a Flint 2: likely fixed by the 2026-10-22 release.
- **#123 / #124** fregatte: firmware update didn't take on Mudi 7; the 2026-12-11 release adds experimental A/B updater support.
- **#127** Tailor: asked for a purge of GL cloud components (GoodCloud, AstroWarp); not started.
- **#128** Bartman: see Open above.
