# Forum readout to-dos

Written by the gl-forums readout from the GL.iNet forum thread for this toolkit.
These are research notes, not a plan: Vincent decides what gets built.
Code references point at `glinet_utils.sh` on `main` (version 2026-12-13, commit b6ddde9).
This branch shares no history with `main` and is never merged.

Last updated: 2026-12-13 11:20 EST
Last post read: #143
Release baseline: #129 (2026-12-11 release, posted Dec 12). Only posts after it are open items.

Release 2026-12-13 is on `main` (b6ddde9). The forum release post for it isn't up yet: it waits on Vincent's OK of the re-dated text.

---

## Open

## #142 / #143 - alans12: Router Health rows greyed out, and a test button for Notification Events - NEW

- **Report (#142, Dec 13 3:34 AM ET, MT6000 on 4.11.4):** Pushover is set up and its test worked, but the Router Health page showed every entry greyed out. They ask for a test button on Notification Events like the one under Notifications.
- **Follow-up (#143, Dec 13 3:43 AM ET):** After clicking to other pages, the page now shows correctly.
- **Unconfirmed:** which tab was greyed out, and why. It may be the same stale page issue as #140 (the page running before a reload), but nothing in the posts proves that. Worth asking which tab and whether they had just updated.
- **Status:** No reply posted yet. A draft covering both posts was offered in the Dec 13 morning readout and waits on Vincent.
- **Feature request options:** today the only way to test is Send Test Notification under Router Health, Notifications.
  1. A Send Test per event on the Notification Events tab (`_ws_health_events` ~line 25051) that sends through `rh_push` (~line 28671) and shows whether the alert was sent or held, for example by quiet hours or rate limits (the same SENT / HELD wording Event History uses).
  2. One test event that runs through the whole checker path, so it also proves the event's Notify and Bypass switches. Adds a row to Event History.
  3. Note only: a line on the Notification Events tab pointing to Send Test Notification.
- **Recommendation from the readout:** option 1.

## #134 - Pro4TLZZ: Ethernet Port page in Access Point mode (Flint 4 SFP+ as LAN) - WAITING ON POSTER

- **Request:** In Access Point mode GL hides the Ethernet Port page, and on a Flint 4 that's the only place to set the SFP+ port to LAN.
- **Status:** Vincent tested it on his Flint 4 (4.11.0 beta7): with Access Point Support on, the page shows all ten ports and can set SFP+ to LAN or WAN. GL's own switch to AP mode had already set SFP+ to LAN. We replied as #139 (Dec 12 10:45 AM ET) and asked for his firmware version. Still waiting on Pro4TLZZ.
- **Fix options:**
  1. Update the comment above `_aps_pages` (~line 27881) that calls a role change on an access point untested: it now has a Flint 4 test.
  2. If his firmware differs and the page doesn't show, check its view name against `_aps_pages` ("ethernet-port", "netport") and add the one his firmware uses.
  3. Optionally add a line to Access Point Support's help that the Ethernet Port page is where a Flint 4 sets SFP+ to LAN.

## #128 - Bartman: ttyd won't install on Flint 4 4.11 beta 7 - WAITING ON POSTER

- **Problem (before the baseline, still open):** ttyd wouldn't install because of firmware package conflicts.
- **Status:** Couldn't reproduce here. The 2026-12-13 release post draft asks Bartman for the exact error and his `apk info` output.

---

## Shipped in 2026-12-13 (on main, not yet announced on the forum)

- **#132 alans12, Firmware Update read FAILED after a successful flash (Flint 2):** whether a flash took is now judged by version and build number, and a Last Update wrongly marked FAILED is checked again. Replied as #135. Once the release post is up, alans12 should see the FAILED record clear after updating the toolkit.
- **Build date ordering:** with the same version, the build date decides which build is newer, so a nightly or beta isn't called older.
- **#140 alans12 (folds in #133), Router Health only showed after a page refresh:** the Admin Panel now reloads once by itself after a toolkit update or any change to GL's menu. Replied as #137 and #141.
- **Newest copy fix:** with a newer copy beside an older installed one, the page runs the newer copy (this was the "Unknown screen" side of #133).
- **Install question at startup:** it now knows which copy is installed, and replacing a newer one defaults to No.
- **Mesh Guest and IoT:** new screen (Network and VPN Tools, option 5) with Restore Mesh Link.

---

## Historical context (before #129)

- **#106** cpu-link exclusion hid the WAN port on a Flint 2: likely fixed by the 2026-10-22 release.
- **#123 / #124** fregatte: firmware update didn't take on Mudi 7; the 2026-12-11 release adds experimental A/B updater support.
- **#127** Tailor: asked for a purge of GL cloud components (GoodCloud, AstroWarp); not started.
- **#128** Bartman: see Open above.
