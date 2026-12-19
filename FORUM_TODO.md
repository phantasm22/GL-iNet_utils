# Forum readout to-dos

Written by the gl-forums readout from the GL.iNet forum thread for this toolkit.
These are research notes, not a plan: Vincent decides what gets built.
Code references point at `glinet_utils.sh` release 2026-12-18 (commit 0ed7104, `main`) unless noted. Older notes below cite 2026-12-15 (b0a724d) line numbers, which may have moved.
This branch shares no history with `main` and is never merged.

Last updated: 2026-12-19 midday readout (EST)
Last post read: #167
Release baseline: #160 (2026-12-18 release post, Dec 18 8:45 AM ET). Only posts after it are open items. Older items below are carried backlog for the next release.

## Open

## Midday Dec 19 - #165 shares the X3000 GPS method, #166 asks for °F again

- **Forum:** four posts after the morning readout. #164 is Vincent's reply to #162 asking how brewie enabled GPS (Dec 19 9:45 AM ET). #165 brewie answers with the X3000 GPS how-to (see #162 / #165 below). #166 gfondeur asks for the Celsius/Fahrenheit choice again and felt ignored (see #166 below). #167 is Vincent's reply to #166 (Dec 19 11:49 AM ET), folding it into the localization request. No new PMs.
- **Replies:** draft A for #165 offered in the midday readout, waits on Vincent's yes. The #163 reply is held until the Wi-Fi country test (see #163).
- **Build session (Dec 19 10:16 AM ET):** Set Thresholds on a phone now puts the unit after each box like GL's own UI (no brackets); 141 page-flow tests pass on the MT3000. Release still held, GitHub still on 0ed7104, waiting on Vincent's go-ahead to push and two README screenshots.

## #166 - gfondeur: Celsius or Fahrenheit choice (asked a third time) - OPEN

- **Request (#166, Dec 19):** gfondeur asks again for a choice between Celsius and Fahrenheit and felt the earlier asks (#147, #153) were ignored.
- **Reply:** Vincent answered in #167 (Dec 19 11:49 AM ET): it's part of the localization request.
- **Code (0ed7104):** no `fmt_temp` helper and no unit setting yet; temperatures show in °C only. See #147 / #153 below for where °C is printed (b0a724d line numbers).
- **Recommendation:** a display only temperature unit setting in the glutils uci config with one shared `fmt_temp` helper; values, setpoints and thresholds stay in °C. Fits the locale settings planned after Lock Down, next to the German translation (bakaran PM).

## Morning Dec 19 - #163 asks for Wi-Fi transmit power control

- **Forum:** one new post. #163 Galenjohn thanks Vincent and asks for Wi-Fi radio output (Tx) power control in a later release (see below). It's also a thank-you to like. No new PMs.
- **Replies:** draft B for #163 was offered in the morning readout and waits on Vincent's yes. Draft A for #162 (brewie, GPS) still waits on his yes too.
- **Build session:** no change since Dec 18 8:07 PM ET. Release still held, GitHub still on 0ed7104, waiting on Vincent's go-ahead and two README screenshots.

## #163 - Galenjohn: Wi-Fi radio output (Tx) power control - ON HOLD (feasibility test)

- **Request (#163, Dec 19):** Galenjohn asks for a way to set the Wi-Fi radios' output (transmit) power in a later release. Also a thank-you post to like.
- **Code (0ed7104):** no txpower code in `glinet_utils.sh`. The radio rows (~line 3385) read band, htmode, MIMO and channel from UCI only. Persistence helpers: `_glpersist_keep_add` (~line 10379) and `_glpersist_reapply_all` (~line 10537). Network and VPN Tools menu header ~line 19362.
- **Options:**
  1. A: read only. Show each radio's Tx power on the radio rows (from `iwinfo <iface> info`, UCI `wireless.<radio>.txpower` as fallback).
  2. B: a Wi-Fi Transmit Power item under Network and VPN Tools that lists allowed levels with `iwinfo <iface> txpowerlist`, writes `wireless.<radio>.txpower`, reloads Wi-Fi and adds the setting to the keep list via `_glpersist_keep_add`.
  3. C: ask Galenjohn which router first. How the MediaTek driver honors txpower and how this overlaps GL's own Wi-Fi power setting are unconfirmed.
- **Reply:** draft B offered in the Dec 19 morning readout. Vincent is holding it until the feasibility test below (Dec 19 9:52 AM ET). Liked.
- **Vincent's goal (Dec 19):** let users set the Wi-Fi country manually, since travel routers can get stuck on EU power limits (he thinks Galenjohn is in the EU). The feature should also allow lowering power, which Vincent does himself for roaming.
- **Feasibility test (on a MediaTek GL router, not run yet):**
  1. Read `uci show wireless | grep -E 'country|txpower'` and `iwinfo <iface> txpowerlist` for each radio.
  2. Set `wireless.<radio>.country=DE`, commit, `wifi reload`, read `txpowerlist` again.
  3. Set `country=US`, commit, `wifi reload`, read `txpowerlist` again.
  4. Compare the max power, then restore the original country and reload.
- **Reading the result:** if the US max is higher than DE, a country plus power feature is viable. If both stop at 20 dBm, GL's power tables cap it and the country setting won't raise power (lowering may still work).
- **Who runs it:** not decided yet (build session or Vincent).

## Bedtime Dec 18 - #162 asks for GPS that survives firmware updates

- **Forum:** two posts after the #160 baseline. #161 bakaran says the load balancing fix works on his Flint 4 (thank-you to like, no reply needed). #162 brewie asks for GPS enablement on the X3000 Spitz that persists across firmware updates (see below). No new PMs.
- **Replies:** draft A for #162 was offered in the bedtime readout and waits on Vincent's yes. Older drafts for #151 and #155 and the held #147/#153 drafts are superseded by the new baseline.
- **Build session (Dec 18 8:07 PM ET):** release still held, GitHub still on 0ed7104. Built and tested: Monitor switches per check (Choose Monitored Checks), Set Thresholds with a per check Forecast, Notification Events regrouped (Bypass renamed Ignore Schedule), and Admin Panel read only cards with gear slide-outs. It folds in the persistence Retry, the SSH fixes (#154) and the stale update fix (#151/#154). Waiting on Vincent's go-ahead to push and two README screenshots.

## Midday Dec 18 - release post #160 is up

- **#160 (Dec 18 8:45 AM ET):** release post for 2026-12-18, including the @bakaran load balancing line. New release baseline; #157/#158 are answered by it.

## #162 / #165 - brewie: GPS enablement on X3000 Spitz that survives firmware updates - OPEN

- **Request (#162, Dec 18):** brewie wants the toolkit to turn on GPS on the X3000 (Spitz) and keep it on after a firmware update.
- **Method from brewie (#165, Dec 19):**
  - Modem: `AT+QGPSCFG="autogps",1` then `AT+QGPS=1`. The setting is stored in the modem's NVRAM, so it survives a reboot; whether it survives a firmware flash is unconfirmed.
  - gpsd package with UCI `gpsd.core`: `device=/dev/mhi_LOOPBACK`, `listen_globally=1`, `enabled=1`.
  - brewie also linked a GPS streamer project of their own.
- **Code (0ed7104):** no GPS code and no modem AT command helper in `glinet_utils.sh`. Persistence helpers: `_glpersist_keep_add` (~line 10379) adds a path to the keep list, `_glpersist_pkgs_sync` (~line 10963) reinstalls packages listed in `/etc/lazarus.list`, and `_glpersist_reapply_all` (~line 10537) reapplies settings after a flash. Network and VPN Tools menu header ~line 19362.
- **Options:**
  1. A (recommended): a GPS item under Network and VPN Tools that sends the two AT commands, installs gpsd, sets the UCI above, adds gpsd to `/etc/lazarus.list` (so `_glpersist_pkgs_sync` reinstalls it) and keeps `/etc/config/gpsd` via `_glpersist_keep_add`.
  2. B: persistence only. Add gpsd to the lazarus list and keep `/etc/config/gpsd` for users who set GPS up by hand.
  3. C: A plus a reapply step in `_glpersist_reapply_all` that reruns `AT+QGPS=1` if the modem setting is lost after a flash.
- **Needs:** a Spitz tester (no X3000 here).
- **Reply:** Vincent answered #162 in #164 (Dec 19 9:45 AM ET) asking how brewie enabled it. Draft A for #165 offered in the Dec 19 midday readout, waits on Vincent's yes.

## #154 - alans12: SSH shown down when disabled on purpose, plus stale update notice - CARRIED BACKLOG

- **Report (#154, Dec 15 8:25 PM ET):** Router Health shows SSH down in red, but he turned SSH off on purpose (he wondered if Tailscale SSH timing out was involved). System Settings doesn't show which SSH is on. Notifications work. He also saw the same stale update notice as #151.
- **Build session findings (Dec 15 ~8:40 PM ET, read only):** the SSH check is just `pidof dropbear` and ignores dropbear `enable=0`. Tailscale SSH isn't involved. The stale update cache (see #151) also hits AdGuardHome, and Check Now still waits for the hour.
- **Options:**
  - 1A: skip the SSH check when dropbear is disabled. 1A+: also show an "SSH off" note in Overview.
  - System Settings (~line 23148): add SSH enabled and From WAN rows, plus a Tailscale SSH (RunSSH) row under VPN Configuration.
  - 5C (stale updates, toolkit and AdGuardHome): clear the cache after an update, compare against the live installed version, and make Check Now force a fresh check.
- **Mocks sent to Vincent (Dec 15 ~8:50 to 8:54 PM ET, nothing built):** a Watched Services card where watching follows GL's own on/off switch and only "don't watch" is stored; Health Checks option 5; Overview "SSH off" note; maybe also watch Tailscale, ZeroTier, Samba, DLNA and UPnP; the System Settings rows above. The stale update fix is agreed.
- **Plan proposed by the build session:** one bug-fix release covering #151 and #154, with one combined reply for #151, #153 and #154. Waiting on Vincent's pick.
- **Build session overnight (Dec 16 ~12:10 AM ET):** built and tested on Vincent's routers: Watched Services, SSH off treated as not watched, SSH and Tailscale SSH rows, and the stale update fix. Nothing committed yet. Still open: the Early warning / Thresholds layout and how health checks link to Notification Events. Nothing on load balancing (#157) yet.
- **Status (Dec 18 morning):** not in release 2026-12-18. The SSH fixes and the stale update fix are still uncommitted and still waiting on Vincent's pick.

- **Status (Dec 18 bedtime):** built into the held release in the build session (SSH fixes plus stale update fix 5C). Not on `main` yet.

## #151 - Bartman: Router Health still shows a toolkit update after updating - CARRIED BACKLOG

- **Report (#151, Dec 15 12:38 PM ET):** the update to 2026-12-15 worked, but Router Health still shows the toolkit as update available.
- **Cause (b0a724d):** the hourly update check `rh_updates` (~line 27648) writes its result to the cache file `/tmp/glinet_health/updates` (`_rh_file updates`, ~line 27448), including `tk=update` and `tk_new`. `rh_check` refreshes that file only once it is an hour old (~line 28398). The Updates rows (`_rh_upd_row Toolkit`, ~line 27617) draw from the cached values, and nothing clears or rewrites the cache after a toolkit self update. The event line (~line 28471) can also log a Toolkit update from the same stale value. #154 shows the same thing, and the build session found AdGuardHome is affected too.
- **Options:**
  1. Delete the cached updates file after a successful self update.
  2. When drawing the row (and when logging the event), compare `tk_new` with the installed version read live from `$SCRIPT_PATH`, and show up to date if they match.
  3. Both (recommended by the readout). The build session's 5C under #154 extends this to AdGuardHome and makes Check Now force a fresh check.
- **Reply:** draft A was offered in the Dec 15 midday readout and still needs Vincent's yes (not re-offered Dec 16 morning). It may be folded into the combined reply for #151, #153 and #154.
- **Status (Dec 18 morning):** not in release 2026-12-18; the fix (5C) is still in the uncommitted build.
- **Status (Dec 18 bedtime):** draft A superseded by the #160 baseline. Fix 5C is built into the held release, likely in the next one.
- **Still missing:** Bartman hasn't sent the ttyd error asked for in #145 (see #128).

## #147 / #153 - gfondeur: Celsius or Fahrenheit choice - CARRIED BACKLOG

- **Request (#147, Dec 13 12:39 PM ET):** thanks for the toolkit, and asks for a choice between Celsius and Fahrenheit. Temperatures show in °C only today. It's also a thank-you post to like.
- **Asked again (#153, Dec 15 4:40 PM ET):** gfondeur asked again about the temperature switch. Held with #147, waiting on Vincent.
- **Status:** still open (before the #150 baseline but unanswered, so kept here). A reply draft (A) was offered in the Dec 13 bedtime readout; Vincent said "not yet" (Dec 13 9:51 PM ET), so it's on hold. #148 (Vincent, 1:01 PM ET) answered #144 but not #147. Liked.
- **Where °C is shown (b0a724d):** `hw_temp_text` ~line 3315; fan menu ~line 7559 and setpoint prompts ~lines 7640-7697; Admin Panel fan rows and fields ~lines 25174-25202; Router Health threshold label ~line 24849. The CPU stress test's `get_temp` (~line 22316) already shows both °C and °F.
- **Options:**
  1. A display-only temperature unit setting in the glutils uci config with one shared `fmt_temp` helper; values, setpoints and thresholds stay in °C.
  2. Show both units everywhere with no setting; may break column widths.
  3. Full unit support, including converted setpoint and threshold input; most test work.
- **Recommendation from the readout:** option 1.
- **Status (Dec 18):** held drafts superseded by the #160 baseline. Planned in locale settings after Lock Down.
- **Asked again (#166, Dec 19):** see #166 under Open; Vincent answered in #167.

## PM - bakaran: German language support (offers to help translate) - BACKLOG

- **Source:** PM from bakaran, Dec 13 (also a GitHub issue on the community repo). bakaran offers to help with a German translation. Backlog; Vincent hasn't picked it up yet.
- **How text is held today (b6ddde9, unchanged in b0a724d):** there's no string table or translation layer. Every message is English written inline: about 800 `print_info` / `print_success` / `print_warning` / `print_error` calls (helpers ~line 1212), over 2,000 `printf` lines, the Admin Panel's `ws_field` labels and `ws_msg` texts (~line 23901), and the page code embedded as a heredoc (~line 16294; page html `lang="en"` ~line 13391). GL's own pages keep their text in `/www/i18n/*.<lang>.json`, which the script already reads for menu names (~line 27892).
- **What a translation layer would take:** a lookup helper (for example `_t KEY` returning text from a per-language file, falling back to English), a language setting in the glutils uci config (or follow GL's own language, unconfirmed where GL stores it), and moving each string behind a key. Column widths and menu alignment would need checks since German text runs longer.
- **Options:**
  1. Start with the Admin Panel only (field labels, messages and page text), with language files that translators like bakaran can fill in. Smallest useful step. (Recommended if Vincent wants it.)
  2. Full toolkit, terminal menus included: a large refactor of thousands of strings, and every new feature then needs keys.
  3. Keep English only for now and say so on the community issue.

## #128 - Bartman: ttyd won't install on Flint 4 4.11 beta 7 - WAITING ON POSTER

- **Problem (before the baseline, still open):** ttyd wouldn't install because of firmware package conflicts.
- **Status:** Couldn't reproduce here. The release post (#145) asked Bartman for the exact error and his `apk info` output. His #151 didn't include it, so still no answer.

## Other carried backlog (before #160)

- **#142 / #143 alans12:** test button on Notification Events (see Ideas below).
- **#144 fregatte:** PCIe ASPM policy control for Mudi 7.
- **#145 / #128 Bartman:** ttyd error never supplied.

---

## Done

- **#167 Vincent (Dec 19 11:49 AM ET):** replied to #166; Celsius/Fahrenheit is part of the localization request.
- **#164 Vincent (Dec 19 9:45 AM ET):** replied to #162 asking how brewie enabled GPS. Answered by #165.
- **#161 bakaran (Dec 18):** load balancing fix works on his Flint 4. No reply needed; a thank-you to like.
- **#160 release post for 2026-12-18:** posted Dec 18 8:45 AM ET with the @bakaran load balancing line. Answers #157/#158. New release baseline.
- **#157 / #158 bakaran, Multi WAN load balancing:** fixed in 2026-12-18 and announced in #160.
- **#155 skywizard (persistence question):** answered by #159 KryptonKid09; draft A superseded by the #160 baseline.
- **#159 KryptonKid09 (Dec 17 5:02 AM ET):** answered skywizard's #155 (persistence through firmware updates works). No reply needed.
- **#156 mainufer (Dec 16 12:55 AM ET):** pointed people to the repo README. No reply needed.
- **#152 bakaran (Dec 15 2:50 PM ET):** thanks, the /tmp/.glfw.* fix works on his Flint 4. No reply needed; a thank-you to like.
- **#150 release post for 2026-12-15:** posted Dec 15 8:05 AM ET. Announces bakaran's /tmp cleanup fix and the Admin Panel tab click fix near #142. #147 and #149 liked. New release baseline.
- **#149 fregatte (Dec 14 1:10 AM ET):** thanked Vincent for #148 and offered to beta test on the Mudi 7. No reply needed since #148 already said he may DM them. A thank-you to like.
- **#145 release post for 2026-12-13:** posted Dec 13 ~11:20 AM ET as a reply to #129. It announces the fixes for #132 and #133/#140, adds Mesh Guest and IoT, asks Pro4TLZZ for his firmware and asks Bartman for the ttyd error.
- **#146 Pro4TLZZ:** on 4.11.0 beta7 too and will test soon, which answers the #134 firmware question. No reply needed.
- **#144 fregatte:** PCIe ASPM policy control (Mudi 7 and others). Vincent answered in #148: it's in the backlog and he may DM fregatte for logs. Next big feature is Lock Down mode.

## Shipped in 2026-12-18 (announced in #160)

- **Beta to beta persistence:** the toolkit is restored after an update to another build of the same firmware version.
- **Admin Panel page and OpenSpeedTest:** restored after any flash that removed them.
- **After the Firmware Update screen:** says what was flashed and lists only what wasn't restored.
- **#157 / #158 bakaran, Multi WAN load balancing:** Router Health now reads internet up with load balancing on.

## Shipped in 2026-12-15 (announced in #150)

- **bakaran PM, /tmp/.glfw.* leftovers from Router Health scheduled checks:** headless runs now get an EXIT trap that runs `_scratch_cleanup` (~line 1528), and `rh_check` calls `_stale_session_sweep` first to clear folders left by earlier runs. Test: `scratch_cleanup`.
- **Near #142 alans12, Admin Panel tab click during Apply or Send Test:** the clicked tab now opens when the action finishes and the result message stays up (`pickTab` / `afterBusy`, page code ~line 14858). Test: `webui_tab_during_action`. The exact greyed-out view in #142 still wasn't reproduced.

## Shipped in 2026-12-13 (announced in #145)

- **#132 alans12, Firmware Update read failed after a successful flash (Flint 2):** whether a flash took is now judged by version and build number, and a Last Update wrongly marked failed is checked again.
- **Build date ordering:** with the same version, the build date decides which build is newer, so a nightly or beta isn't called older.
- **#140 alans12 (folds in #133), Router Health only showed after a page refresh:** the Admin Panel now reloads once by itself after a toolkit update or any change to GL's menu.
- **Newest copy fix:** with a newer copy beside an older installed one, the page runs the newer copy (the "Unknown screen" side of #133).
- **Install question at startup:** it now knows which copy is installed, and replacing a newer one defaults to No.
- **Mesh Guest and IoT:** new screen (Network and VPN Tools, option 5) with Restore Mesh Link.

---

## Ideas and historical context (before #160)

- **#142 / #143 alans12 (MT6000, 4.11.4): test button on Router Health Notification Events.** Kept as an idea. The greyed-out rows in #142 cleared after changing pages (#143). A related Admin Panel bug (tab click during Apply or Send Test ignored and status blanked) shipped in 2026-12-15 and was announced in #150; the exact greyed-out view wasn't reproduced. The morning draft was never posted and was closed as superseded by #145. Options if wanted: (1) a Send Test per event on the Notification Events tab (`_ws_health_events` ~line 25070) through `rh_push` (~line 28691), showing sent or held (recommended); (2) one synthetic event through the whole checker path; (3) a note pointing to Send Test Notification.
- **#134 Pro4TLZZ: Ethernet Port page in Access Point mode (Flint 4 SFP+ as LAN).** Tested fine on Vincent's Flint 4 beta7, and Pro4TLZZ is on beta7 too (#146). Possible tidy-up: update the comment above `_aps_pages` (~line 27900) that calls a role change on an access point untested.
- **#106** cpu-link exclusion hid the WAN port on a Flint 2: likely fixed by the 2026-10-22 release.
- **#123 / #124** fregatte: firmware update didn't take on Mudi 7; the 2026-12-11 release adds experimental A/B updater support.
- **#127** Tailor: asked for a purge of GL cloud components (GoodCloud, AstroWarp); not started.
- **#128** Bartman: see Open above.
