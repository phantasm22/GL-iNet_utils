# Forum readout to-dos

Written by the gl-forums readout from the GL.iNet forum thread for this toolkit.
These are research notes, not a plan: Vincent decides what gets built.
Code references point at `glinet_utils.sh` version 2026-12-15 (commit b0a724d) unless noted. `main` is now release 2026-12-18 (commit 0ed7104), so line numbers may have moved.
This branch shares no history with `main` and is never merged.

Last updated: 2026-12-18 07:50 EST (morning readout; no new posts or PMs, release 2026-12-18 on `main`)
Last post read: #159
Release baseline: #150 (2026-12-15 release post, Dec 15 8:05 AM ET). Only posts after it are open items. The 2026-12-18 release post becomes the new baseline once it's posted.

## Open

## Morning Dec 18 - release 2026-12-18 is out, release post waiting on Vincent

- **Forum:** no new posts after #159 and no new PMs.
- **Release 2026-12-18 on `main` (0ed7104, pushed about 3:10 AM ET Dec 18):** beta to beta persistence, the Admin Panel page and OpenSpeedTest restored after any flash, a new After the Firmware Update result screen, and the Multi WAN load balancing fix for bakaran (#157/#158). It replaces the 2026-12-16 hotfix, which was never pushed on its own.
- **Not in it, still open:** the stale update notice fix (#151 Bartman, #154 point 5) and the SSH fixes (#154 alans12). Those stay in the uncommitted Watched Services / SSH build.
- **Replies:** the release post (draft A) is drafted and waits on Vincent's yes. It includes an @bakaran line that replaces the old bakaran draft B. Draft A for #151 still waits on Vincent's yes; the #155 draft stays optional.
- **Build session, not in the repo:** a persistence Retry feature, planned for the next release.

## Morning Dec 17 - #159 answered #155, hotfix still waiting

- **Forum:** one new post. #159 KryptonKid09 (Dec 17 5:02 AM ET) answered skywizard's #155 himself: the toolkit lets you pick what persists through firmware updates and it works well. No reply needed; the #155 draft (A) is now optional. No new PMs.
- **Hotfix 2026-12-16:** still waiting on Vincent's push go-ahead. `main` is unchanged (b0a724d).
- **Replies:** hold the bakaran reply (#157/#158, draft B) until the hotfix is out. Draft A for #151 still waits on Vincent's yes.

## Bedtime Dec 16 - 2026-12-16 hotfix tested, ready for Vincent to push

- **Forum:** no new posts after #158 and no new PMs through the bedtime readout (9:48 PM ET).
- **Build session (Dec 16 ~2:08 PM ET):** hotfix 2026-12-16 finished testing. Full Flint 4 run with no failures and the mesh hub flash tests passed. It has bakaran's load balancing fix (#157/#158) and the beta to beta persistence fix (plus restoring the Admin Panel page and OpenSpeedTest after a flash). Ready for Vincent to push; not on `main` yet (`main` is still b0a724d).
- **Replies:** hold the bakaran reply (#157/#158, draft B) until the hotfix is released. Drafts for #151, #155 and #157/#158 still wait on Vincent's yes.

## Midday Dec 16 - 2026-12-16 hotfix in progress

- **Forum:** no new posts after #158 and no new PMs through 12:48 PM ET.
- **Build session (Dec 16 12:39 to 12:48 PM ET):** building hotfix 2026-12-16 as a separate copy of 2026-12-15 with only two fixes (about 53 lines). The Watched Services / SSH build stays out of it.
  - bakaran load balancing (#157/#158): the Router Health route parser now reads multipath `nexthop` lines and skips dead ones (option 1 below). Checked with the Flint 4's own awk.
  - Toolkit persistence across a beta to beta firmware update: the check now compares the firmware build too, and restores the Admin Panel page and OpenSpeedTest if a flash removed them.
  - New e2e tests pass; CHANGELOG and version are set. Still testing on the Flint 4 (suite) and the hub (reboot test). Nothing pushed yet.
- **Replies:** hold the bakaran reply (#157/#158, draft B) until the hotfix is released. Drafts for #151, #155 and #157/#158 still wait on Vincent's yes.

## #157 / #158 - bakaran: Router Health says internet down with multi WAN Load Balancing - SHIPPED in 2026-12-18

- **Report (#157 and #158, Dec 16 5:25 and 5:48 AM ET):** with multi WAN Load Balancing on, Router Health shows the internet as down. bakaran fixed `_rhc_route_dev` locally for multipath routes.
- **Cause (b0a724d):** `_rhc_route_dev` (~line 27269) takes the dev from the first line of `ip route show default`. A multipath (ECMP) default route has no dev on its first line; the devs sit on the `nexthop` lines below it, so it returns empty. Then `rhc_via` (~line 27281) is empty and `rh_check` (~line 28401) sets net=down. The awk also never resets its value per line.
- **Options:**
  1. Make it multipath aware: take the first `nexthop` that isn't dead or linkdown. (Recommended by the readout.)
  2. Option 1 plus a fallback to an uplink that is up from `rhc_uplinks`.
  3. Show all live nexthops, for example "WAN + WAN2 (load balanced)".
- **Not verified:** GL's exact ECMP route output on a real load balanced router. The fix rests on bakaran's example.
- **Reply:** a draft was offered in the Dec 16 morning readout (relayed as B) and needs Vincent's yes. Hold it until the 2026-12-16 hotfix is released.
- **Status (Dec 16 midday):** option 1 is built into hotfix 2026-12-16 and being tested; not pushed.
- **Status (Dec 16 bedtime):** hotfix 2026-12-16 tested clean on the Flint 4 and mesh hub; ready for Vincent to push. Not on `main` yet.
- **Status (Dec 18 morning):** shipped in release 2026-12-18 (0ed7104). The release post draft tells bakaran (replaces draft B). Close once that post is up.

## #154 - alans12: SSH shown down when disabled on purpose, plus stale update notice - OPEN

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

## #151 - Bartman: Router Health still shows a toolkit update after updating - OPEN

- **Report (#151, Dec 15 12:38 PM ET):** the update to 2026-12-15 worked, but Router Health still shows the toolkit as update available.
- **Cause (b0a724d):** the hourly update check `rh_updates` (~line 27648) writes its result to the cache file `/tmp/glinet_health/updates` (`_rh_file updates`, ~line 27448), including `tk=update` and `tk_new`. `rh_check` refreshes that file only once it is an hour old (~line 28398). The Updates rows (`_rh_upd_row Toolkit`, ~line 27617) draw from the cached values, and nothing clears or rewrites the cache after a toolkit self update. The event line (~line 28471) can also log a Toolkit update from the same stale value. #154 shows the same thing, and the build session found AdGuardHome is affected too.
- **Options:**
  1. Delete the cached updates file after a successful self update.
  2. When drawing the row (and when logging the event), compare `tk_new` with the installed version read live from `$SCRIPT_PATH`, and show up to date if they match.
  3. Both (recommended by the readout). The build session's 5C under #154 extends this to AdGuardHome and makes Check Now force a fresh check.
- **Reply:** draft A was offered in the Dec 15 midday readout and still needs Vincent's yes (not re-offered Dec 16 morning). It may be folded into the combined reply for #151, #153 and #154.
- **Status (Dec 18 morning):** not in release 2026-12-18; the fix (5C) is still in the uncommitted build.
- **Still missing:** Bartman hasn't sent the ttyd error asked for in #145 (see #128).

## #155 - skywizard: does the toolkit survive a firmware update? - OPTIONAL REPLY

- **Question (#155, Dec 15 9:23 PM ET):** new user asks whether the toolkit stays installed after a firmware update.
- **Code (b0a724d):** install asks whether to persist and defaults to yes (~line 12365); Toolkit Management has a Persistence switch (~line 25710); the post-update check flags it (~line 20583).
- **Reply:** draft A was offered in the Dec 15 bedtime readout and still needs Vincent's yes before posting.
- **Related (Dec 16 midday):** the 2026-12-16 hotfix being tested keeps the toolkit installed across beta to beta firmware updates, which may be worth mentioning in the reply once it ships.
- **Related (Dec 16 bedtime):** that persistence fix finished testing and is ready for Vincent to push.
- **Answered by another user (Dec 17):** #159 KryptonKid09 told skywizard the toolkit lets you pick what persists through firmware updates and it works well. Draft A is now optional.
- **Related (Dec 18):** the beta to beta persistence fix shipped in release 2026-12-18.

## #147 / #153 - gfondeur: Celsius or Fahrenheit choice - OPEN

- **Request (#147, Dec 13 12:39 PM ET):** thanks for the toolkit, and asks for a choice between Celsius and Fahrenheit. Temperatures show in °C only today. It's also a thank-you post to like.
- **Asked again (#153, Dec 15 4:40 PM ET):** gfondeur asked again about the temperature switch. Held with #147, waiting on Vincent.
- **Status:** still open (before the #150 baseline but unanswered, so kept here). A reply draft (A) was offered in the Dec 13 bedtime readout; Vincent said "not yet" (Dec 13 9:51 PM ET), so it's on hold. #148 (Vincent, 1:01 PM ET) answered #144 but not #147. Liked.
- **Where °C is shown (b0a724d):** `hw_temp_text` ~line 3315; fan menu ~line 7559 and setpoint prompts ~lines 7640-7697; Admin Panel fan rows and fields ~lines 25174-25202; Router Health threshold label ~line 24849. The CPU stress test's `get_temp` (~line 22316) already shows both °C and °F.
- **Options:**
  1. A display-only temperature unit setting in the glutils uci config with one shared `fmt_temp` helper; values, setpoints and thresholds stay in °C.
  2. Show both units everywhere with no setting; may break column widths.
  3. Full unit support, including converted setpoint and threshold input; most test work.
- **Recommendation from the readout:** option 1.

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

---

## Done

- **#159 KryptonKid09 (Dec 17 5:02 AM ET):** answered skywizard's #155 (persistence through firmware updates works). No reply needed.
- **#156 mainufer (Dec 16 12:55 AM ET):** pointed people to the repo README. No reply needed.
- **#152 bakaran (Dec 15 2:50 PM ET):** thanks, the /tmp/.glfw.* fix works on his Flint 4. No reply needed; a thank-you to like.
- **#150 release post for 2026-12-15:** posted Dec 15 8:05 AM ET. Announces bakaran's /tmp cleanup fix and the Admin Panel tab click fix near #142. #147 and #149 liked. New release baseline.
- **#149 fregatte (Dec 14 1:10 AM ET):** thanked Vincent for #148 and offered to beta test on the Mudi 7. No reply needed since #148 already said he may DM them. A thank-you to like.
- **#145 release post for 2026-12-13:** posted Dec 13 ~11:20 AM ET as a reply to #129. It announces the fixes for #132 and #133/#140, adds Mesh Guest and IoT, asks Pro4TLZZ for his firmware and asks Bartman for the ttyd error.
- **#146 Pro4TLZZ:** on 4.11.0 beta7 too and will test soon, which answers the #134 firmware question. No reply needed.
- **#144 fregatte:** PCIe ASPM policy control (Mudi 7 and others). Vincent answered in #148: it's in the backlog and he may DM fregatte for logs. Next big feature is Lock Down mode.

## Shipped in 2026-12-18 (release post drafted, not posted yet)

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

## Ideas and historical context (before #150)

- **#142 / #143 alans12 (MT6000, 4.11.4): test button on Router Health Notification Events.** Kept as an idea. The greyed-out rows in #142 cleared after changing pages (#143). A related Admin Panel bug (tab click during Apply or Send Test ignored and status blanked) shipped in 2026-12-15 and was announced in #150; the exact greyed-out view wasn't reproduced. The morning draft was never posted and was closed as superseded by #145. Options if wanted: (1) a Send Test per event on the Notification Events tab (`_ws_health_events` ~line 25070) through `rh_push` (~line 28691), showing sent or held (recommended); (2) one synthetic event through the whole checker path; (3) a note pointing to Send Test Notification.
- **#134 Pro4TLZZ: Ethernet Port page in Access Point mode (Flint 4 SFP+ as LAN).** Tested fine on Vincent's Flint 4 beta7, and Pro4TLZZ is on beta7 too (#146). Possible tidy-up: update the comment above `_aps_pages` (~line 27900) that calls a role change on an access point untested.
- **#106** cpu-link exclusion hid the WAN port on a Flint 2: likely fixed by the 2026-10-22 release.
- **#123 / #124** fregatte: firmware update didn't take on Mudi 7; the 2026-12-11 release adds experimental A/B updater support.
- **#127** Tailor: asked for a purge of GL cloud components (GoodCloud, AstroWarp); not started.
- **#128** Bartman: see Open above.
