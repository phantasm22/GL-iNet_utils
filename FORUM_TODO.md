# Forum readout to-dos

Written by the gl-forums readout from the GL.iNet forum thread for this toolkit.
These are research notes, not a plan: Vincent decides what gets built.
Code references point at `glinet_utils.sh` on `main` (version 2026-12-11).
This branch shares no history with `main` and is never merged.

Last updated: 2026-12-12 21:55 EST
Last post read: #141
Release baseline: #129 (2026-12-11 release, posted Dec 12). Only posts after it are open items.

---

## #132 - alans12: Firmware Update shows installed and also failed (Flint 2) - UPDATED

- **Problem:** After a successful flash on a Flint 2, the Firmware Update status showed the new version as installed and checked, while the last update read FAILED.
- **Status:** We replied today as #135 (10:17 AM ET). The build session on Vincent's Mac found the cause: the 4.11.4 image's file name doesn't match the version label the router reports, so the post-flash check judged a successful flash as failed. Its fix is in version 2026-12-12 (only `glinet_utils.sh` and `CHANGELOG.md` changed). A second full Beryl 7 run passed all 2,627 checks, including 27 new firmware checks. Not committed or pushed yet. Still waiting on Vincent's go for the full pre-push gate and his own look at the Firmware Update screen. No follow-up from alans12 yet.
- **Fix options:**
  1. Ship the 2026-12-12 build: `_fw_health` (line ~20392) judges a flash by version plus build number instead of the label string (`[ "$FW_CUR_LABEL" = "$want" ]`), and repairs history records that were wrongly marked FAILED.
  2. Before pushing, explain the one unexplained difference in the build session's run: 229 menu screens recorded versus 230 the run before.
  3. Once shipped, a short follow-up to alans12 that updating the toolkit should clear the FAILED record on its own.

## #133 - alans12: Router Health missing after updating the toolkit - ANSWERED, folds into #140

- **Problem:** After updating the toolkit, alans12 didn't see Router Health and asked for the right update procedure.
- **Status:** We replied as #137 (Dec 12 10:39 AM ET) with the update steps. In #140 alans12 confirmed Router Health appeared once they clicked the refresh icon on the System Tweaks page, so the update itself worked and this is answered on the forum side. The remaining work is the menu refresh in #140. Close this item once the build session's update hand-off reproduction (started 12:47 PM ET Dec 12) doesn't show anything new.
- **Earlier fix options** (only if the reproduction still shows a problem in the terminal menu):
  1. Check the hand-off in `apply_update` (line ~1945), which copies to `$SCRIPT_PATH.new` and execs it.
  2. `_webui_refresh_if_stale` (line ~16386) returns early when the toolkit runs from `/tmp`, so a copy started from there never rewrites the page.
  3. Show the running version in the main menu header so a poster can tell at a glance which copy is running.

## #134 - Pro4TLZZ: Ethernet Port page in Access Point mode (Flint 4 SFP+ as LAN) - UPDATED

- **Request:** In Access Point mode GL hides the Ethernet Port page, and on a Flint 4 that's the only place to set the SFP+ port to LAN.
- **Status:** Vincent tested it on his Flint 4 (4.11.0 beta7): with Access Point Support on, the page shows all ten ports and can set SFP+ to LAN or WAN. GL's own switch to AP mode had already set SFP+ to LAN. We replied today as #139 (10:45 AM ET) and asked for his firmware version. Waiting on Pro4TLZZ.
- **Fix options:**
  1. Update the comment above `_aps_pages` (line ~27394) that calls a role change on an access point untested: it now has a Flint 4 test.
  2. If his firmware differs and the page doesn't show, check its view name against `_aps_pages` ("ethernet-port", "netport") and add the one his firmware uses.
  3. Optionally add a line to Access Point Support's help that the Ethernet Port page is where a Flint 4 sets SFP+ to LAN.

## #140 - alans12: Router Health only showed after a page refresh - NEW

- **Problem:** Follow-up to our #137. Router Health did not show in the Admin Panel menu until alans12 clicked the refresh icon at the top of the System Tweaks page. They suggest on-page text near the toolkit version and the update buttons saying a refresh is needed.
- **Status:** We replied as #141 (Dec 12 9:49 PM ET) saying we'll look at having the menu refresh on its own after an update, or at least add a note by the update buttons. Vincent's call on which.
- **Likely cause:** GL's Admin Panel reads its menu once at page load, so pages a toolkit update adds don't appear until the page reloads. (From a code read, not verified on a router.)
- **Fix options:**
  1. Reload the page automatically when an update run from Toolkit Management finishes, the same way the code already does for Access Point Support (`_ws_result_reload` ~line 23998 sets `glreload`). The update job's directory or name wasn't confirmed. Covers page updates only.
  2. On page load, compare the panel's menu with the toolkit's page list (for example a hash) and show a refresh banner or reload once if they differ. Also covers updates run from the terminal.
  3. Note only: a line next to the version row and update buttons (`ws_act update` ~line 25542) saying to refresh the page after an update.
- **Recommendation from the readout:** option 1, plus option 2 if terminal updates matter.

---

## Historical context (before #129)

- **#106** cpu-link exclusion hid the WAN port on a Flint 2: likely fixed by the 2026-10-22 release.
- **#123 / #124** fregatte: firmware update didn't take on Mudi 7; the 2026-12-11 release adds experimental A/B updater support.
- **#127** Tailor: asked for a purge of GL cloud components (GoodCloud, AstroWarp); not started.
- **#128** Bartman: ttyd wouldn't install on Flint 4 4.11 beta 7 because of firmware package conflicts; no reproduction yet.
