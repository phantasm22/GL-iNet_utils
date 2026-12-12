# Forum readout to-dos

Written by the gl-forums readout routine from the GL.iNet forum thread for this toolkit.
These are research notes, not a plan: Vincent decides what gets built.
Code references point at `glinet_utils.sh` on `main` (version 2026-12-11).
This branch shares no history with `main` and is never merged.

Last updated: 2026-12-12 09:33 EST
Last post read: #134

---

## #123 / #124 - fregatte: firmware update doesn't take on Mudi 7 (E5800)

- **Problem:** On a Mudi 7, an update started from the toolkit (4.10.2 beta7 to 4.10.3 beta1, then 4.10.3 to 4.10.4) rebooted onto the old firmware. GL's own Upgrade page worked. Persisted packages and the Web Terminal tweak didn't come back. The reporter pointed at GL's A/B updater and its `/lib/upgrade/keep.d` keep list, and saw fw_printenv / NVMEM warnings they couldn't tie to the failure.
- **Status:** The 2026-12-11 release (post #129) adds experimental A/B support and mirrors the keep list into keep.d. Not yet confirmed by the reporter, and Vincent has no Mudi 7.
- **Fix options:**
  1. Ask fregatte to test the 2026-12-11 build and post Router Health's firmware check, which now quotes the A/B updater's own last error (`_fw_health`, reading the abfota log).
  2. If it still fails, compare the toolkit's hand-off with GL's Upgrade page: `_fw_ab_cmd` (staging in `/cache/ufs`, `abfota_update -p`, `start-fota -k`) and `_fw_ab_test`.
  3. If persistence is still lost, check that `_ab_keep_sync` (keep.d mirror, near `_fw_ab_platform`) runs before the flash and on every persistence change.

## #128 - Bartman: ttyd won't install on Flint 4 firmware 4.11 beta 7

- **Problem:** Turning on the Web Terminal fails with "Failed to install ttyd". apk refuses with "breaks: world", naming zh-cn LuCI language packages and netifyd. The firmware's own package set conflicts with the feed.
- **Status:** Reported Dec 7, no reply yet. The 2026-12-11 release waits for GL's first-boot netifyd install to finish, which may or may not be the cause here.
- **Fix options:**
  1. Ask Bartman to retry on 2026-12-11, several minutes after boot, and post apk's full error (`install_package` now prints it).
  2. When apk's error contains "breaks: world", say the firmware's own package list is broken and offer Package System Repair (`pkg_repair_now`) instead of a plain failure. Hook point: `install_package` before `fail_report`, used by `_ttyd_enable_flow`.
  3. If the conflict is only GL's preinstalled packages, check whether the ttyd binary can come from the firmware image (`_pkg_in_rom` / `_pkg_from_rom`) on this build.

## #132 - alans12: Firmware Update shows installed and checked, but also failed (Flint 2)

- **Problem:** After updating, the Firmware Update status looks contradictory: the version is current and checked, but something reads failed. The reporter thinks the update worked. The screenshot isn't readable as text, so which row says failed is a guess.
- **Status:** Needs the screenshot read or a reply asking which row.
- **Fix options:**
  1. Likely cause: "Last Update" shows the newest history record (`_fw_hist_latest`), which can be an older FAILED attempt while Version already matches. In `_fw_status_rows`, when the current version equals that record's target, show it as OK or add a note like "since installed".
  2. Alternatively, have `_fw_health` mark the old record as superseded once a later install (from GL's Upgrade page or elsewhere) reaches the same version.
  3. Rename "Checked" to make clear it's when the catalogue was read, not that the install was verified (`_fw_checked`).

## #133 - alans12: Router Health page missing after updating the toolkit

- **Problem:** After updating, Router Health didn't appear (most likely the Admin Panel menu entry). Asks for the right update procedure.
- **Status:** No reply yet.
- **Fix options:**
  1. Reply with the procedure: update, then start the toolkit once over SSH (startup runs `_webui_refresh_if_stale`), then reload the Admin Panel page.
  2. `apply_update` re-execs the new copy, but `_webui_refresh_if_stale` returns early when the toolkit runs from `/tmp`. If he runs a downloaded copy from `/tmp`, the page never gets the new Router Health screen. Consider refreshing the page from the installed copy in that case.
  3. Check that a stale GL menu cache isn't hiding the new `glutils-health` entry (`_webui_complete`, `glwebui_cachebust`).

## #134 - Pro4TLZZ: Ethernet Port page in Access Point mode (Flint 4 SFP+ as LAN)

- **Request:** In AP mode GL hides the Ethernet Port page, and on Flint 4 that's the only place to switch the SFP+ port to LAN.
- **Status:** Access Point Support (System Tweaks, option 9) already lists Ethernet Port among the pages it shows again (`_aps_pages`). A code comment notes changing a port's role on an access point is untested.
- **Fix options:**
  1. Reply pointing to Access Point Support and ask him to confirm the page shows and the SFP+ change sticks.
  2. If the page doesn't show on Flint 4 firmware, check its view name against `_aps_pages` ("ethernet-port", "netport") and add the Flint 4's.
  3. Test a real role change (SFP+ to LAN) on an access point and drop the "untested" caveat or warn on the page.

## #127 - Tailor: feature, remove GL cloud components (GoodCloud, AstroWarp)

- **Request:** A purge option that fully removes GoodCloud and AstroWarp, citing GL's GoodCloud security incident.
- **Status:** New request. Today the toolkit only shows their state (`_uci_view_cloud`, `_ws_uci_cloud`).
- **Fix options:**
  1. A reversible "Disable cloud services" switch: turn off gl-cloud and AstroWarp in UCI and stop/disable their services, with a backup to undo.
  2. A full removal of the packages, with a warning that it may break GL pages and firmware updates may bring them back, plus persistence handling.
  3. Decline, and document how to turn them off in GL's own settings.

## #106 - cpu-link exclusion "heavy handed" (Flint 2 port mapping)

- **Problem:** Leaving out the CPU's link when mapping ports hid the WAN port on a Flint 2 on OP25 / 4.8.3.
- **Status:** Likely resolved. The 2026-10-22 release leaves out only the CPU's internal link and no longer lists USB network devices as ports; gfondeur confirmed it worked (#117).
- **Fix options:**
  1. Close this item unless someone reports it again.
