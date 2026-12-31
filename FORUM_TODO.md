# Forum readout to-dos

Written by the gl-forums readout from the GL.iNet forum thread for this toolkit.
These are research notes, not a plan: Vincent decides what gets built.
Code references point at `glinet_utils.sh` release 2026-12-20 (commit 7c76235) unless noted; current `main` is 2026-12-23_19:05 (00d9b14). Older notes cite 0ed7104 or b0a724d line numbers, which may have moved.
This branch shares no history with `main` and is never merged.

Last updated: 2026-12-30 bedtime readout (EST)
Last post read: #192
Release baseline: #186 (2026-12-23_19:05 release post, also covers 2026-12-23, Dec 24 10:14 AM ET). Only posts after it are open items. Older items below are carried backlog.
No release is waiting for an announcement: 2026-12-23_19:05 (00d9b14) is current `main` and was announced in #186.
**Vincent's decision (Dec 21 3:49 PM ET):** hold all separate drafts (#174 skywizard, #176 Bartman, the 2026-12-20 release post) and answer everything in one combined release post. That post (2026-12-20 + 2026-12-21 fixes, Bartman #176, skywizard #174, twistedddx #178/#181) was posted as #182 on Dec 22.

## Open

## Dec 30 - GitHub issues added, #191 / #192 on the forum

- **Forum:** #191 Vincent (Dec 28 12:54 PM ET) answered #190 gfondeur; the fix itself is still open (see #190 below). #192 FraPra (Dec 30 1:50 PM ET) asks what happens to the open GitHub issues, some 2 to 3 months old. A question only, no code work.
- **GitHub issues:** now part of the readout. Issue numbers overlap between Vincent's repo (phantasm22/GL-iNet_utils) and the community mirror (GLiNet-Community-Scripts/GL-iNet_utils), so every entry names its repo. All five open issues got a reply from Vincent on Dec 30; none has been closed.
- **Build session:** nothing new since Dec 24 4:39 PM ET (MT3000 still reported down).

## GitHub issues

### phantasm22/GL-iNet_utils #1 - lostboy86: zram won't start on X2000 Spitz - OPEN (likely GL firmware)

- **Report (Sep 20):** zram swap won't start on an X2000 on 4.x firmware (kernel 5.4.213).
- **Finding:** GL's `kmod-zram` / `zsmalloc` package needs `__might_sleep`, which that kernel doesn't export, so the module can't load. Looks like GL's package, not the script.
- **Script option:** detect the failed module load (for example `modprobe zram` failing, or no `/sys/block/zram0` after it) and say so on the Zram Swap screen instead of a generic failure. Reporter offered remote tests.

### phantasm22/GL-iNet_utils #2 - uDEV2019: show eMMC lifetime - OPEN (feature)

- **Ask (Oct 10):** show the eMMC's wear and lifetime.
- **Today:** not in the script. Hardware info shows only the `Physical eMMC` size (~line 3281 at 00d9b14).
- **Option:** read `life_time` and `pre_eol_info` from `/sys/block/mmcblk0/device` and show them beside the `Physical eMMC` line, hidden when those files are absent.

### phantasm22/GL-iNet_utils #3 - Maki711: Slate 7 zram reads SERVICE DOWN while swapping - LIKELY FIXED IN 2026-12-11

- **Report (Dec 11):** Zram Swap shows SERVICE DOWN on a Slate 7 though swap works.
- **Fix:** 2026-12-11 (CHANGELOG: zram's check reads the swap table directly; `_zram_service_up` greps `/proc/swaps`, ~line 7083 at 00d9b14). Waiting on Maki711 to confirm; keep open until then.

### Community mirror #1 - bakaran: German translation - BACKLOG

- Same as the German language item below (localization backlog).

### Community mirror #2 - bakaran: health checks leave /tmp/.glfw folders - FIXED IN 2026-12-15

- **Fix:** 2026-12-15 (CHANGELOG: scheduled health checks no longer leave a temporary folder in RAM; `_scratch_cleanup` EXIT trap, ~line 1533 at 00d9b14). Not closed.

## Midday Dec 28 - Vincent leans to option C for #190

- **Forum:** no posts after #190. **PMs:** none new.
- **#190:** Vincent leans toward option C (Recommended becomes a button or key). See #190 below. The reply to gfondeur is not posted yet; it's in the AI checker gate.
- **Build session:** nothing new since Dec 24 4:39 PM ET.

## Morning Dec 28 - #190 gfondeur, switched off Recommended AdGuardHome lists come back

- **Forum:** one new post, #190 gfondeur (Dec 27 11:13 PM ET), a bug report. See #190 below. **PMs:** none new as of 7:48 AM ET.
- **Reply:** answered in #191 (Dec 28 12:54 PM ET).
- **Build session:** nothing new since Dec 24 4:39 PM ET (MT3000 still reported down).

## #190 - gfondeur: Recommended AdGuardHome lists switched off show as on again - OPEN

- **Report (#190, Dec 27 11:13 PM ET):** on the AdGuardHome Lists page, Recommended allow/block lists they switched off show as on again every time the page opens, so the page keeps suggesting them and an Apply would add them back.
- **Cause (00d9b14):** `_agh_build_lists` (~line 5213) sets `ti=1; te=1` for every Recommended row at line 5227, whatever is installed; other rows use the installed state (`ti=$oi; te=$oe`). Same builder feeds the menu (`manage_agh_lists`) and the Admin Panel (`_ws_agh_lists` / `_wj_agh_lists`). Not reproduced on a router.
- **Options:**
  1. A (suggested, not yet confirmed by Vincent): pre-select Recommended only at first setup, when no catalog list is installed in `config.yaml`; otherwise `ti=$oi; te=$oe` like the other rows.
  2. B: keep a persisted file of rows the user switched off and skip pre-selecting those.
  3. C: no pre-select at all, plus a Select Recommended button.
- **Vincent's leaning (Dec 28 12:50 PM ET, his words):** "I'm also thinking that recommended becomes a button/key to set." Option C. A leaning, not a final spec.
- **Suggested shape for C (the readout's suggestion, not Vincent's):**
  - In `_agh_build_lists` every row starts at its installed state (`ti=$oi; te=$oe`), with no pre-select for Recommended.
  - The terminal Lists Manager gets an `[R] Recommended` key. R is unused on that prompt (checked at 00d9b14: P, N, #, C, 0, ? only).
  - The Admin Panel Lists page gets a Recommended button.
  - Both only stage install and enable for the Recommended rows; Confirm or Apply still does the work.
  - A short hint shows when no catalog list is installed yet.
- **Status:** Vincent decides; nothing built. Not reproduced on a router.

## Bedtime Dec 26 - #189 TCDemo777

- **Forum:** #189 TCDemo777 (Dec 26 1:48 PM ET) thanks Vincent and says RouterPilot will credit the toolkit and keep the GPLv3 notice. That settles the #184 reuse question. No reply needed; to like next time a thread is signed in to post. No other posts. **PMs:** none new as of 9:50 PM ET.
- **Build session:** nothing new since Dec 24 4:39 PM ET (MT3000 still reported down).

## Morning Dec 25 - quiet

- **Forum:** no posts after #188. **PMs:** none new as of 7:50 AM ET.
- **Correction:** #188 names the X2000, XE3000 and X300B as GPS models (not only the X2000), and says keeping GPS working across firmware upgrades is the main ask, the rest nice to have. Updated in the GPS backlog item. GPS stays backlog, not planned.
- **Build session:** nothing new since Dec 24 4:39 PM ET (MT3000 still reported down).

## Bedtime Dec 24 - #188 brewie, X2000 has GPS too

- **Forum:** #188 brewie (Dec 24 3:37 PM ET) answers #187 and says the X2000 has GPS too. No reply needed; GPS stays on the backlog, not planned. No posts after #188. **PMs:** none new as of 9:50 PM ET.
- **Build session (Dec 24 4:39 PM ET):** first 24 hour soak cut on the mesh hub (16.1) found no toolkit leak in 17.5 judged hours; the fleet lost power twice overnight, not from the toolkit or its tools. The MT3000 (192.168.12.248) is down: the Mac's adapter for it (en8) has no link since the power losses. Pushes are blocked until it's back or marked away in `e2e/fleet.list`. Vincent is thinking about relocating routers.

## Afternoon Dec 24 - #187 brewie answered, GPS to backlog

- **Forum:** #187 Vincent (Dec 24 2:25 PM ET) answered brewie #183: the GPS idea goes on the backlog with no promise of when or if, since it's X3000 specific and he has no X3000 to test on, and he asked whether anyone else would use it. No posts after #187.
- **GPS:** moved to backlog, not planned. The phase 1 testing ask in the midday draft was never sent. Nothing for the build session.

## Midday Dec 24 - #185 / #186 posted, brewie reply drafted

- **Forum:** #185 Vincent (Dec 24 10:11 AM ET) said yes to #184 TCDemo777. #186 Vincent (10:14 AM ET) posted the 2026-12-23_19:05 release post, which also covers 2026-12-23. New release baseline. No posts after #186 and no new PMs as of 12:48 PM ET.
- **#183 brewie:** off hold. A reply is drafted and waits on Vincent's yes; not posted. (Dropped; #187 sent instead, see Afternoon Dec 24.)
- **Build session:** nothing new to start. The brewie GPS work waits on brewie's answers.

## Morning Dec 24 - #184 TCDemo777, two releases on `main`

- **Forum:** one new post. #184 TCDemo777 (Dec 24 5:37 AM ET): likes the native AdGuardHome updater and asks to add it to their RouterPilot project, with credit and a GitHub link. Answered yes in #185 at midday; settled, see Done.
- **Releases:** 2026-12-23 (5fd35b1) and 2026-12-23_19:05 (00d9b14) are on `main`. One forum post for both was drafted, then posted as #186. See Released in 2026-12-23 and 2026-12-23_19:05 below.
- **Fixed by these releases:** the build session's low priority bug "a page shows no result when the job start reply is lost" (2026-12-23, Admin Panel). See Morning Dec 22.
- **#183 brewie:** stays on hold (Vincent, Dec 23); the reply isn't re-offered each readout. (Taken off hold Dec 24, see Midday Dec 24.)

## Bedtime Dec 22 - brewie #183 GPSD Manager design

- **Forum:** no new posts after #183 and no new PMs as of the bedtime readout.
- **#183 brewie (Dec 22 11:50 AM ET):** long GPSD Manager design for the X3000 Spitz (untested code). Added to the brewie GPS item below. Reply draft offered at midday, not posted.

## Morning Dec 22 - 2026-12-21 on `main`, combined release post drafted

- **Release:** 2026-12-21 pushed to GitHub `main` (2dc4d45): Admin Panel "Invalid params" fix (Delete Selected, adding an SSH key) for Bartman #176; Admin Panel on custom GL web ports and the Web Terminal following Force HTTPS for twistedddx #178/#181; Beryl temperature sensor and more. See Released in 2026-12-21 below.
- **Forum:** nothing new after #181. **PMs:** none new.
- **Replies:** one combined release post drafted (A), waiting on Vincent's yes. Not posted.
- **Build session, low priority bugs:** (1) a page shows no result when the job start reply is lost - FIXED IN 2026-12-23 (Admin Panel: a change whose answer was lost on the way to the browser still ends with its result line); (2) AdGuard Home shows not supported for about 4 min after boot. 2026-12-23 rechecks the Updates readings after persistence finishes following a firmware update (AdGuardHome read NOT SUPPORTED until the next hourly check); not marked fixed, since the bug was seen after a plain boot.
- **Build session, test router:** Flint 2 on 8.1 is stuck on 4.11.5 with no WAN link (firmware side, not the toolkit). Waiting on Vincent in the build session.

## Bedtime Dec 21 - #177 to #181, combined release post pending

- **Forum:** #177 skywizard switched to the toolkit and prefers Kitty over the Web Terminal (no reply needed). #178 twistedddx (6:35 PM ET, Flint 4 4.11.0 beta7): Admin Panel shows down at install and the install fails though the pages load. #179 Vincent asked for port info and diagnostics. #180 Vincent told Bartman a fix for #176 is ready for the next release and to delete backups one at a time meanwhile. #181 twistedddx (8:32 PM ET) confirms GL's web ports moved off 80/443 with Force HTTPS; install still says the page did not come up. See #178 / #181 below.
- **Build session:** pushing the next release (custom GL web ports + Force HTTPS fix for twistedddx, Admin Panel URL, no 30 s fail wait; both test routers passed suites). Not on `main` at 9:48 PM ET. Its own backlog: lockout guard misses web sessions on custom ports; Web Terminal blank when the panel is opened over HTTPS; failure Details shows routine log lines; installer service port setting.
- **Replies:** none offered. One combined release post gets drafted once the new release lands (see Vincent's decision above).
- **PMs:** none new.
- **New backlog (Vincent, Dec 21 5:04 PM ET):** web only router stats module with charts. See Router stats module below.

## Midday Dec 21 - #176 Bartman can't delete AdGuardHome backups

- **Forum:** one new post. #176 Bartman (Dec 21 10:51 AM ET) gets an error deleting AdGuardHome backups, with a screenshot the readout couldn't open (see #176 below). No new PMs at midday.
- **Replies:** draft B for #176 offered in the midday readout. Draft A for #174 (skywizard) re-offered. Both wait on Vincent's yes.
- **To like:** #170 TCDemo777, #171 gfondeur, #175 avkdm.

## Morning Dec 21 - #174 / #175

- **Forum:** #174 skywizard asked whether the toolkit can run on a Flint 4 mesh node and show the main router's data; the post was later edited to say they installed it on the node and like it (AdGuard Home beta update, backup). Revised draft A offered. #175 avkdm says the downgrade to 4.11.2 OP25 worked with settings kept (to like, no reply needed).
- **Build session overnight:** replaying old bug tests (30 of 47 settled). No Tx power DE vs US results; nothing forum facing.

## Bedtime Dec 20 - release 2026-12-20 on `main`

- **Release:** 2026-12-20 pushed to GitHub `main` (7c76235): Admin Panel "Unknown error occurred" retry on GL 4.3 (Beryl MT1300) and the blank Web Terminal fix on the Flint 4. See Released in 2026-12-20 below. Not announced on the forum yet; draft B offered.
- **Build session evening:** Router Health truth layer checks across five routers; two real toolkit bugs logged as known.

## #178 / #181 - twistedddx: Admin Panel shows down at install on custom GL web ports - FIXED IN 2026-12-21

- **Report (#178, Dec 21 6:35 PM ET):** Flint 4 on 4.11.0 beta7. At install the Admin Panel page check reports down and the install fails, though the pages load. #179 Vincent asked for port info and diagnostics.
- **Follow up (#181, 8:32 PM ET):** GL's web ports were moved off 80/443 with Force HTTPS on. Install still says the page did not come up.
- **Fix (shipped in 2026-12-21, 2dc4d45):** `gl_web_ports` reads GL's real ports; the page check tries HTTP on his port, then HTTPS; the panel URL uses the HTTPS port; no 30 s wait on failure.
- **Not yet checked:** the exact combo (both ports custom + Force HTTPS) on a real router.
- **Reply:** in the combined release post.

## #176 - Bartman: error deleting AdGuardHome backups - FIXED IN 2026-12-21

- **Report (#176, Dec 21 10:51 AM ET):** deleting AdGuardHome backups fails with an error. A screenshot is attached but couldn't be read from the cloud, so the error text and whether it was the terminal menu or the Admin Panel are unknown.
- **Code (7c76235):**
  - Terminal menu: `delete_agh_backups` (~line 6155) builds a pick list in `/tmp/agh_del_map` and deletes from it.
  - Admin Panel: `_wj_agh_backups` (~line 27500) handles `save | restore | delete`; delete reads the chosen backups from `ws_args` as a `bk` comma list.
  - `bk_delete` (~line 2452) runs `rm -f ... 2>/dev/null`, so a real rm failure is hidden and the caller can't report why.
- **Options:**
  1. Admin Panel `bk` argument format doesn't match what the page sends (separator mismatch): log the raw `bk` value and accept comma, space or newline separators.
  2. Stale menu map file: `/tmp/agh_del_map` left from an earlier run points at backups that no longer exist. Clear it at the start of `delete_agh_backups` and check each entry still exists.
  3. Surface rm failures: drop the `2>/dev/null` in `bk_delete` (or capture stderr) and report which file failed and why.
- **Status:** shipped in 2026-12-21 (2dc4d45) as the Admin Panel "Invalid params" fix: several ticked rows or a value with a symbol (Delete Selected, adding an SSH key) no longer fail; the page gives GL's web server its own rules for its values. This likely covers Bartman's error (the screenshot is still unread, so unconfirmed). #180 told Bartman a fix was coming. Announced in the combined release post once Vincent approves it.

## #174 - skywizard: toolkit on a Flint 4 mesh node - ANSWER IN COMBINED RELEASE POST

- **Question (#174, Dec 21):** can the toolkit run on a Flint 4 mesh node and show the main router's data? Edited later: installed it on the node and likes it (AdGuard Home beta update, backup). #177: switched to the toolkit, prefers Kitty over the Web Terminal.
- **Reply:** separate draft A on hold (Vincent, Dec 21 3:49 PM ET); answered in the combined release post.

## #163 - Galenjohn: Wi-Fi radio output (Tx) power control - ON HOLD (feasibility test)

- **Request (#163, Dec 19):** a way to set the Wi-Fi radios' transmit power. Liked.
- **Vincent's goal (Dec 19):** let users set the Wi-Fi country manually, since travel routers can get stuck on EU power limits.
- **GL panel findings:** GL's Wireless page already has TX Power Max/High/Medium/Low (4.3, 4.9.0 on BE3600, 4.11) but no country control; 4.11 reads `wireless_country` only to filter channels. Lowering power is already covered by GL (Vincent, Dec 19 3:33 PM ET).
- **Feasibility test:** on a MediaTek GL router, compare `iwinfo <iface> txpowerlist` max with `wireless.<radio>.country=DE` vs `US` (`wifi reload` between), then restore. Sent to the build session Dec 19 3:30 PM ET (Beryl 7 on 4.11, Beryl OG on 4.3). Results still not reported as of Dec 21 midday.
- **Reading the result:** if US raises the max, build a Wi-Fi Country option (write `wireless.<radio>.country`, reload, keep via `_glpersist_keep_add`). If not, answer Galenjohn by pointing to GL's TX Power setting.
- **Reply:** held until the test result.

## #166 / #147 / #153 - gfondeur: Celsius or Fahrenheit choice - PLANNED

- **Request:** asked three times (#147, #153, #166). Vincent answered in #167 (Dec 19): part of the localization request.
- **Recommendation:** display only temperature unit setting in the glutils uci config with one shared `fmt_temp` helper; values, setpoints and thresholds stay in °C. Planned with locale settings after Lock Down, next to the German translation.
- **Where °C is shown (b0a724d):** `hw_temp_text` ~line 3315; fan menu ~line 7559 and setpoint prompts ~lines 7640-7697; Admin Panel fan rows ~lines 25174-25202; Router Health threshold label ~line 24849. `get_temp` in the CPU stress test (~line 22316) already shows both.

## Community mirror issue #1 - bakaran: German language support - BACKLOG

- **Source:** GitHub issue #1 on the community mirror (GLiNet-Community-Scripts/GL-iNet_utils), Dec 12. bakaran offers to help translate. Part of localization, with #166 below.
- **Today:** no string table; all text is inline English (`print_*` helpers, `printf`, Admin Panel `ws_field` / `ws_msg`, page heredoc with `lang="en"`). GL keeps its own text in `/www/i18n/*.<lang>.json`.
- **Options:** 1) Admin Panel first with language files translators can fill (recommended if wanted); 2) full toolkit including terminal menus; 3) English only for now.

## #128 / #145 - Bartman: ttyd won't install on Flint 4 4.11 beta 7 - WAITING ON POSTER

- Couldn't reproduce. #145 asked for the exact error and `apk info` output; never supplied.

## #162 / #165 / #168 / #183 / #188 - brewie: GPS on X3000 Spitz that survives firmware updates - BACKLOG, NOT PLANNED (Vincent, Dec 24)

- **Method (#165):** modem `AT+QGPSCFG="autogps",1` then `AT+QGPS=1` (stored in modem NVRAM, survives reboot; survival across a flash unconfirmed). gpsd with UCI `gpsd.core`: `device=/dev/mhi_LOOPBACK`, `listen_globally=1` (port 2947), `enabled=1`.
- **Confirmed working (#168):** 3D fix in `cgps`, feed into Home Assistant's GPSD integration.
- **Persistence helpers (0ed7104 line numbers):** `_glpersist_keep_add` (~line 10379), `_glpersist_pkgs_sync` (~line 10963, reinstalls packages in `/etc/lazarus.list`), `_glpersist_reapply_all` (~line 10537).
- **Options:**
  1. A: a GPS item under Network and VPN Tools that sends the AT commands, installs gpsd, sets the UCI, adds gpsd to `/etc/lazarus.list` and keeps `/etc/config/gpsd` via `_glpersist_keep_add`.
  2. B: persistence only (lazarus list plus keep `/etc/config/gpsd`) for hand-built setups.
  3. C: A plus a reapply step in `_glpersist_reapply_all` that reruns `AT+QGPS=1` if the modem setting is lost after a flash.
- **Needs:** a Spitz tester (brewie likely). Vincent didn't want the #168 reply draft (Dec 19).
- **#183 (Dec 22 11:50 AM ET), GPSD Manager proposal (untested code):** a GPSD Manager submenu with source pick, service control, diagnostics and config. gpsd local only by default, LAN access opt in through an explicit firewall rule, never WAN. AT commands go through the modem control path, never to `/dev/mhi_LOOPBACK`. USB GPS later, with only one source active at a time.
- **Repo:** no GPS code yet (checked Dec 22).
- **Status (Dec 24):** Vincent thinks it doesn't fit the toolkit: X3000 specific, and he has no X3000 to test on. On backlog with no promise of when or if; nothing planned and nothing for the build session.
- **#187 Vincent (Dec 24 2:25 PM ET):** told brewie the GPS idea goes on the backlog, no promise of when or if, because it's X3000 specific and he has none to test on, and asked whether anyone else would use it. The earlier phase 1 draft (brewie testing, two read only commands) was dropped and never sent.
- **#188 brewie (Dec 24 3:37 PM ET):** says the X2000, XE3000 and X300B have GPS too, and that keeping GPS working across firmware upgrades is the main ask, with the rest nice to have. Those models' modems and GPS device paths are unchecked (the method above is for the X3000's `/dev/mhi_LOOPBACK`). No reply needed; still backlog, not planned.

## Router stats module with charts - BACKLOG (Vincent, Dec 21 5:04 PM ET)

- **Ask:** a router stats module with graphs, web only (Admin Panel), plugin like; skips the terminal (maybe just an on/off and history length in the menu).
- **Design sketch:** the router samples CPU, temps, memory, WAN, Wi-Fi clients and per device traffic (Router Health data + nlbwmon) into a rolling history (RAM for short history, eMMC/USB for long, sparse writes on NOR flash). Served over the Admin Panel websocket as JSON; the browser draws it with bundled uPlot (no CDN). Optional Prometheus export later.
- **When:** scope with the build session after the Bartman release.
- **Related idea:** open source DPI instead of GL's (netifyd local only, nDPI/ntopng heavy, nlbwmon light).

## Other carried backlog

- **#142 / #143 alans12:** test button on Router Health Notification Events (see Ideas below).
- **#144 fregatte:** PCIe ASPM policy control for Mudi 7.

---

## Done

- **#192 FraPra (Dec 30 1:50 PM ET):** asks what happens to the open GitHub issues. Question only, no code work.
- **#191 Vincent (Dec 28 12:54 PM ET):** answered #190 gfondeur. The fix is still open.
- **#189 TCDemo777 (Dec 26 1:48 PM ET):** RouterPilot will credit the toolkit and keep the GPLv3 notice; settles #184. No reply needed; to like.
- **#188 brewie (Dec 24 3:37 PM ET):** X2000, XE3000 and X300B have GPS too; persistence across firmware upgrades is the main ask. No reply needed; added to the GPS backlog item.
- **#187 Vincent (Dec 24 2:25 PM ET):** answered brewie #183; GPS goes on the backlog, no promise. Settled.
- **#186 release post for 2026-12-23_19:05 (Dec 24 10:14 AM ET):** also covers 2026-12-23. New release baseline.
- **#185 Vincent (Dec 24 10:11 AM ET):** said yes to #184 TCDemo777 reusing the native AdGuardHome updater in RouterPilot. #184 liked. Settled, nothing to build.
- **#182 release post for 2026-12-21 (Dec 22):** the combined post for 2026-12-20 and 2026-12-21 (Bartman #176, skywizard #174, twistedddx #178/#181). New release baseline.
- **#180 Vincent (Dec 21):** told Bartman #176 a fix is ready for the next release; delete backups one at a time meanwhile.
- **#179 Vincent (Dec 21):** answered #178 twistedddx, asked for port info and diagnostics.
- **#177 skywizard (Dec 21):** switched to the toolkit, prefers Kitty over the Web Terminal. No reply needed.
- **#175 avkdm (Dec 21):** downgrade to 4.11.2 OP25 worked, settings kept. No reply needed; to like.
- **#173 Vincent:** answered #172 avkdm (safe to downgrade 4.11.5 to 4.11.2 OP25 with Keep Settings).
- **#171 gfondeur (Dec 20):** agrees with #170. No reply needed; to like.
- **#170 TCDemo777 (Dec 20):** compliment on the project. No reply needed; to like.
- **#169 release post for 2026-12-19:** posted Dec 20 ~11:10 AM ET with four screenshots (Overview, Set Thresholds, Choose Monitored Checks, Notification Events) and the @alans12 SSH and @Bartman stale update lines. New release baseline.
- **#167 Vincent (Dec 19):** replied to #166; Celsius/Fahrenheit is part of localization.
- **#164 Vincent (Dec 19):** asked brewie how GPS was enabled; answered by #165.
- **#161 bakaran (Dec 18):** load balancing fix works. To like.
- **#160 release post for 2026-12-18:** answers #157/#158.

## Released in 2026-12-23_19:05 (00d9b14, current `main`, announced in #186)

- **Router Health:** a WAN switched off with the cable still in reads DOWN (it read DOWN (no cable)); the Toolkit and AdGuardHome update rows show the version installed now, and an older one reads UPDATE AVAILABLE.
- **Bandwidth Limiter:** guest, IoT and LAN limits come back as soon as GL.iNet's own QoS restart removes them (it took up to a minute).
- **AdGuardHome:** after a firmware downgrade Config reads INCOMPATIBLE (version too new) or ERROR when AdGuardHome is on but not running; with INCOMPATIBLE, item 1 is Update AdGuardHome and the screen names restoring a backup as the other way back.
- **Remote LAN Access:** shows the router's current LAN in Access Point mode, and a LAN's real size.
- **VPN MTU Optimizer:** a connected OpenVPN client reads CONNECTED (it read DISCONNECTED).
- **Toolkit wide:** the Change Log viewer and Remote LAN Access's detection no longer leave a scratch file in RAM; old ones are cleared at startup.
- **Release post:** combined with 2026-12-23, posted as #186 on Dec 24.

## Released in 2026-12-23 (5fd35b1, announced in #186)

- **Router Health:** Router mode check is now Network mode (OK, N TO RESTORE, ERROR), also counts Access Point Support's Turn Back On; WAN failover reads OK / FAILED OVER / UNKNOWN / NOT AVAILABLE; a setting that didn't come back stays offered as NOT RESTORED; Updates rechecked once persistence finishes after a firmware update; AdGuardHome update row uses the AdGuardHome screen's words.
- **Admin Panel page:** a change whose answer was lost on the way to the browser still ends with its result line (build session low priority bug (1), see Morning Dec 22).
- **AdGuardHome:** a missing startup script reads ERROR (missing startup script).
- **Access Point Support:** Tailscale comes back on after a firmware update in Access Point mode.
- **Zram Swap:** comes back on after a firmware update.
- **Release post:** combined with 2026-12-23_19:05, posted as #186 on Dec 24.

## Released in 2026-12-21 (2dc4d45, announced in #182)

- **#176 Bartman:** Admin Panel no longer fails with "Invalid params" when several rows are ticked or a value has a symbol (Delete Selected, adding an SSH key).
- **#178 / #181 twistedddx:** the page works when GL's Admin Panel is on other ports (it read service down and enabling it said it failed); a failed enable shows only real web server errors.
- **Web Terminal:** follows GL's Force HTTPS, uses its own port and opens in its own tab on an https Admin Panel.
- **Also:** Remote LAN Access counts browser sessions on the Admin Panel's real ports; Router Health reads the Beryl's temperature sensor and the Services row live; Toolkit Management's Update row uses Router Health's check when the toolkit couldn't check; Zram Swap and LibreSpeed Persistence count /etc/config as kept; Access Point Support writes no scratch file into its backup folder.
- **Release post:** combined with 2026-12-20, posted as #182 on Dec 22.

## Released in 2026-12-20 (7c76235, announced in #182)

- **Admin Panel "Unknown error occurred" on GL 4.3 (Beryl MT1300):** a retry added to GL's own ubus connect while the toolkit page is on, removed when it's turned off.
- **Blank Web Terminal on the Flint 4:** uses whichever login the router has (firmware that keeps login only in `/usr/bin`); an existing setup is repaired at startup and by Router Health's check; a missing login shows as down.
- **README:** Router Health screenshots updated to this release.
- **Release post:** announced in the combined post #182 on Dec 22.

## Shipped in 2026-12-19 (announced in #169)

- **#154 alans12:** Router Health no longer reads SSH switched off in GL's Admin Access as down.
- **#151 Bartman:** an update already installed no longer shows as available; Check Router Health Now checks again.
- **Persistence retry:** retries what a firmware update removed and couldn't put back (1 min, 5 min, 15 min, 1 h, then every 6 h and on internet up; stops after 10 days).
- **Router Health:** Monitor switch per check, Forecast per free-space check, Notification Events grouped with Bypass renamed Ignore Schedule, Admin Panel Router Health in five tabs with gear slide-outs.

## Shipped in 2026-12-18 (announced in #160)

- Beta to beta persistence; Admin Panel page and OpenSpeedTest restored after any flash; After the Firmware Update screen lists only what wasn't restored; #157 / #158 bakaran Multi WAN load balancing reads internet up.

## Shipped in 2026-12-15 (announced in #150)

- community mirror issue #2 (bakaran) /tmp/.glfw.* leftovers cleaned; Admin Panel tab click during Apply or Send Test (near #142).

## Shipped in 2026-12-13 (announced in #145)

- #132 Firmware Update read failed after a successful flash; build date ordering; #140 / #133 Router Health only after refresh; newest copy fix; install question at startup; Mesh Guest and IoT screen.

---

## Ideas and historical context (before #169)

- **#142 / #143 alans12: test button on Router Health Notification Events.** Options if wanted: (1) a Send Test per event on the Notification Events tab through `rh_push` (recommended); (2) one synthetic event through the whole checker path; (3) a note pointing to Send Test Notification.
- **#134 Pro4TLZZ:** Ethernet Port page in Access Point mode (Flint 4 SFP+ as LAN) tested fine on beta7. Possible tidy-up of the comment above `_aps_pages` calling it untested.
- **#106** cpu-link exclusion hid the WAN port on a Flint 2: likely fixed by 2026-10-22.
- **#123 / #124** fregatte: Mudi 7 firmware update; 2026-12-11 added experimental A/B updater support.
- **#127** Tailor: purge of GL cloud components (GoodCloud, AstroWarp); not started.
