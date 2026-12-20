# GL.iNet Utilities Script for OpenWrt Routers

```
   _____ _          _ _   _      _
  / ____| |        (_) \ | |    | |
 | |  __| |  ______ _|  \| | ___| |_
 | | |_ | | |______| | . ` |/ _ \ __|
 | |__| | |____    | | |\  |  __/ |_
  \_____|______|   |_|_| \_|\___|\__|

         GL.iNet Router Toolkit

```

> 🛠️ One script for monitoring, tuning and maintaining GL.iNet routers. Use it two ways: as menus in an SSH terminal, or as **Router Toolkit** pages inside GL.iNet's own Admin Panel. Both show the same checks, settings and wording.

---

## Features

Every feature below is in the terminal menus and on the Admin Panel page, unless it says otherwise.

- 🩺 **Router Health** *(new)*
  - **Health checks in the background:** memory, storage, temperature, services, the last boot, the internet and every uplink in GL.iNet's Multi-WAN list, plus firmware, AdGuardHome and toolkit updates. Every 15 minutes by default, anywhere from 1 minute to 7 days.
  - **Warning before it runs out:** memory and every disk are tracked over time. A steady fall that will reach a critical level within its forecast (2 hours, or your own up to 24) shows as LOW with an estimate ("out in ~1 h") before anything falls over.
  - **Choose what's monitored:** every check has a Monitor switch, from memory and storage to reboots and updates. One that's off isn't checked at all: no row, no event, no notification.
  - **Push notifications** through Pushover, ntfy or PagerDuty. Choose the events, the days and hours they may send, and immediate messages, a daily summary or both. Urgent events can ignore the schedule, and a problem's end sends a "back" message.
  - **Remote Monitoring:** the router checks in with an outside service, which alerts you when it goes silent (an outage, a power cut or a crash). Healthchecks.io is built in, Uptime Kuma works too, and so does any other check-in URL.
  - **Event History:** what the checks found and what happened to each notification. After a firmware update it also names anything set to persist that didn't come back.
  - When something needs a look, the main menu says so in one line above the menu.
- 🖥️ **Hardware Information**
  - CPU load and frequency, a full RAM breakdown (free, used, available, cache), storage, uptime, temperatures and fan speed.
  - Network ports with link speeds, and each Wi-Fi radio's band, protocol, MIMO and channel.
  - Hardware crypto acceleration (AES-CE, NEON) checked at the kernel level, for OpenVPN and WireGuard.
  - MAC, serial and device ID are masked until you reveal them, so it's safe to screen-share.
- 🛠️ **AdGuardHome Control Center**
  - Enable, disable, restart or recover AdGuardHome, and switch between the firmware's Stable build and the Beta channel.
  - Curated allow/blocklists with a Memory Impact meter, so you can see what a list costs before you add it.
  - Storage limits, Zram Swap, direct access to AdGuardHome's own web UI, and updates through it.
  - Backups that survive firmware updates, and a repair that restores missing files from the firmware itself.
- ⚙️ **System Tweaks**
  - **Fan Control:** fan-on temperature, speed range and a static speed, shown in the Admin Panel.
  - **Zram Swap:** compressed RAM swap for routers with 512 MB or less, to keep AdGuardHome and friends from running out of memory.
  - **Web Terminal:** a `>_` button in the Admin Panel that opens a full Linux terminal (ttyd) you can drag, resize and minimise. Works over HTTP and HTTPS.
  - **Switch Position Indicator:** shows which way the router's side switch is set, on the Admin Panel's button settings.
  - **Package and Persistence Manager:** install common command-line tools and choose what survives a firmware update: packages, and the toolkit's own features and settings. Sizes include dependencies, and it shows the free space you'll have before you apply.
  - **Package System Repair:** finds and fixes a corrupted package database or index, on opkg and apk.
  - **Firmware Update:** update, downgrade, switch channel or reinstall from GL.iNet's own catalogue. Before flashing it lists what won't survive, checks there's enough memory, and verifies the download, checksum, signature and image. After the update it checks that everything meant to persist came back. Experimental support for routers that use GL.iNet's A/B updater (Mudi 7).
  - **Access Point Support** *(new)*: in Access Point mode, GL.iNet hides pages that still work there (WireGuard and OpenVPN Server, Tailscale, ZeroTier, AdGuard Home, DNS, LAN). The toolkit brings them back and fixes what breaks on an access point: VPN server clients can reach the network, Tailscale advertises the access point's network, and Guest and IoT can travel to the main router on VLANs. Switching back to Router mode turns back on what GL.iNet's switch turned off.
  - **Toolkit Management:** install the toolkit as the `glinet_utils` command, keep it across firmware updates, switch the Admin Panel page on or off, view the change log, and choose the display style for your terminal.
- 📊 **System Benchmarks**
  - VPN and crypto (WireGuard ChaCha20, OpenVPN AES-256-GCM, RSA), CPU thermal stress, disk and memory speed, each ranked on a leaderboard of GL.iNet routers. Plus DNS latency.
  - Ookla Speedtest (speedtest-go on MIPS routers, which Ookla doesn't support), and LibreSpeed, iPerf3 and OpenSpeedTest servers for testing from your own devices.
- 🔐 **Network and VPN Tools**
  - **VPN MTU Optimizer:** finds your WireGuard and OpenVPN tunnels and recommends the right MTU for each, so tunnel traffic stops fragmenting. The value is written into GL.iNet's own VPN settings, so it shows in the Admin Panel and survives a reboot.
  - **Remote LAN Access:** shows which devices can reach which across a tunnel, in both directions, and why. Detects the remote network, adds routes, and applies firewall changes with a 30-second automatic undo, so a wrong setting can't lock you out.
  - **Network Bandwidth Limiter:** download and upload limits on any network the router has (LAN, guest, IoT, a VLAN or a VPN tunnel), with whether each one can reach the router itself. It steps aside where GL.iNet's own client speed limits or QoS are in use.
  - **SSH Key Management:** add, view and remove authorised keys, and keep them across firmware updates.
  - **Mesh Guest & IoT:** carry the main router's Guest and IoT networks to GL.iNet mesh nodes on their own VLANs, kept apart from the main network, using GL.iNet's own mesh setting.
- 📋 **System Configuration Viewer:** read-only views of Wi-Fi, network, firewall, VPN, system and GoodCloud settings. Terminal only.
- 🔄 **Self-updater:** checks GitHub when it starts and updates in place. The Admin Panel page updates with it.

Tested on the Beryl (MT1300), Beryl AX, Beryl 7, Brume 3, Flint 2, Flint 3, Flint 4, Mango 2 and Slate 7, on GL.iNet firmware 4.3 through 4.11 and the OpenWrt 25 betas. Every release runs about 4,300 automated checks on real routers first.

---

## 🚀 Installation

1. SSH into your GL.iNet router:

```
ssh root@192.168.8.1
```

2. Download the script:

```
wget -O glinet_utils.sh https://raw.githubusercontent.com/phantasm22/GL-iNet_utils/main/glinet_utils.sh && chmod +x glinet_utils.sh
```

3. Run it:

```
./glinet_utils.sh
```

The first time it starts, it offers three things. You can say no to any of them and turn it on later:

- **Install it as a system command**, so you can type `glinet_utils` from anywhere (System Tweaks → Toolkit Management).
- **Add the Router Toolkit page to the Admin Panel** (System Tweaks → Toolkit Management).
- **Turn on Router Health** checks (Router Health → Health Checks).

---

## 🧭 Admin Panel page

With the page on, a **Router Toolkit** group appears in the Admin Panel's menu, with one page per toolkit screen. It uses the Admin Panel's login and follows its light or dark theme. Settings work like GL.iNet's own pages: switches and values in each card, with one Apply under them, and the gear at a card's top right opens a slide-out for its detailed settings. Long tasks show their progress in a banner, with the full log a click away.

<table>
  <tr>
    <td><img src=".github/screenshots/01-router-health.png" alt="Router Health overview"><br><sub>Router Health: everything at a glance</sub></td>
    <td><img src=".github/screenshots/02-notification-events.png" alt="Router Health notification events"><br><sub>Choose which events notify, and which ignore the schedule</sub></td>
  </tr>
  <tr>
    <td><img src=".github/screenshots/03-notifications.png" alt="Router Health notifications and push service"><br><sub>Notifications and the push service</sub></td>
    <td><img src=".github/screenshots/04-notification-schedule.png" alt="Router Health notification schedule"><br><sub>When notifications may send, day by day</sub></td>
  </tr>
  <tr>
    <td><img src=".github/screenshots/05-hardware.png" alt="Hardware Information"><br><sub>Hardware Information (MAC, serial and device ID masked)</sub></td>
    <td><img src=".github/screenshots/06-agh-control-center.png" alt="AdGuardHome Control Center"><br><sub>AdGuardHome Control Center</sub></td>
  </tr>
  <tr>
    <td><img src=".github/screenshots/07-vpn-benchmark.png" alt="VPN and Crypto Benchmark leaderboard"><br><sub>VPN &amp; Crypto Benchmark leaderboard</sub></td>
    <td><img src=".github/screenshots/08-firmware-update.png" alt="Firmware Update"><br><sub>Firmware Update</sub></td>
  </tr>
  <tr>
    <td><img src=".github/screenshots/09-packages.png" alt="Package and Persistence Manager"><br><sub>Packages: install and persist in one place</sub></td>
    <td><img src=".github/screenshots/10-ap-support.png" alt="Access Point Support"><br><sub>Access Point Support on a router in Access Point mode</sub></td>
  </tr>
</table>

---

## 💻 Terminal menus

Run `glinet_utils` (or `./glinet_utils.sh`) over SSH. Every menu has `[?]` Help, and `0` goes back. The web terminal (`>_` in the Admin Panel) works too.

Main Menu

```
1️⃣  Show Hardware Information
2️⃣  AdGuardHome Control Center
3️⃣  System Tweaks
4️⃣  System Benchmarks
5️⃣  Network and VPN Tools
6️⃣  View System Configuration (UCI)
7️⃣  Router Health
0️⃣  Exit
❓  Help
```

Router Health

```
1️⃣  Health Checks
2️⃣  Notifications
3️⃣  Remote Monitoring
4️⃣  Event History
5️⃣  Enable Persistence
0️⃣  Main Menu
❓  Help
```

AdGuardHome Control Center

```
1️⃣  Disable AdGuardHome          (Enable / Restart / Reinstall / Recover, matching its state)
2️⃣  Manage Allow/Blocklists
3️⃣  Advanced Settings
4️⃣  Backup & Recovery Suite
5️⃣  Logs & Maintenance
🆑  Reset to Factory Settings (Start Over)
0️⃣  Main Menu
❓  Help
```

System Tweaks

```
1️⃣  Device Fan Settings
2️⃣  Manage Zram Swap
3️⃣  Web-UI Terminal Interface
4️⃣  Switch Position Indicator
5️⃣  Package and Persistence Manager
6️⃣  Package System Repair
7️⃣  Toolkit Management
8️⃣  Firmware Update
9️⃣  Access Point Support
0️⃣  Main Menu
❓  Help
```

System Benchmarks

```
1️⃣  CPU Thermal Stress Test
2️⃣  VPN & Crypto Benchmark
3️⃣  Disk I/O Benchmark
4️⃣  Memory I/O Benchmark
5️⃣  DNS Latency Benchmark
6️⃣  Ookla Internet Speedtest
7️⃣  LibreSpeed Speed Test Server
8️⃣  iPerf3 Network Speed Test Server
9️⃣  OpenSpeedTest Server
0️⃣  Main Menu
❓  Help
```

Network and VPN Tools

```
1️⃣  VPN MTU Optimizer
2️⃣  Remote LAN Access
3️⃣  Network Bandwidth Limiter
4️⃣  SSH Key Management
5️⃣  Mesh Guest & IoT
0️⃣  Main Menu
❓  Help
```

System Configuration Viewer

```
1️⃣  Wireless Networks
2️⃣  Network Configuration
3️⃣  Firewall
4️⃣  VPN Configuration
5️⃣  System Settings
6️⃣  Cloud Services
0️⃣  Main Menu
❓  Help
```

The menus adapt to your terminal: emoji and colour in modern terminals (macOS Terminal, iTerm, Windows Terminal, Termius, the web terminal), and plain symbols that line up in PuTTY. You can pick the style yourself in System Tweaks → Toolkit Management → Display Settings.

---

## 🔧 Requirements

- A GL.iNet router running GL.iNet firmware (4.x) or OpenWrt-based firmware
- SSH access as root
- An internet connection for updates, package installs and benchmarks
- Extra packages (lscpu, stress and so on) are installed when a feature needs them, with whichever package manager the router has: `opkg`, or `apk` on firmware 4.11 / OpenWrt 25 and later

---

## ⚙️ Updating

The toolkit checks for updates when it starts. You can also update from System Tweaks → Toolkit Management, or from the Admin Panel page.

To update by hand:

```bash
wget -O glinet_utils.sh https://raw.githubusercontent.com/phantasm22/GL-iNet_utils/main/glinet_utils.sh
chmod +x glinet_utils.sh
./glinet_utils.sh
```

---

## 🗑️ Uninstall / Cleanup

Turn off what the toolkit added to the Admin Panel first, so GL.iNet's pages go back to how they were:

- **System Tweaks → Toolkit Management:** disable the Admin Panel page and the toolkit's persistence.
- **System Tweaks → Web-UI Terminal Interface:** uninstall the Web Terminal.
- **System Tweaks → Access Point Support:** disable it, if you turned it on.
- **Router Health:** disable health checks and Remote Monitoring.

Then delete the script and the system command:

```bash
rm -f glinet_utils.sh /usr/sbin/glinet_utils
sed -i '\|/usr/sbin/glinet_utils|d' /etc/sysupgrade.conf
rm -rf /etc/glinet_utils     # the toolkit's settings, history and backups (AdGuardHome backups too)
```

Packages the toolkit installed (zram-swap, stress, ttyd and so on) can be removed in the Package and Persistence Manager before you delete the script, or by hand with `opkg remove` (or `apk del` on newer firmware).

---

## ❤️ Credits & Author

Created by **phantasm22**
https://github.com/phantasm22

Inspired by the need for a simple, powerful toolkit tailored for GL.iNet routers.
If you have a utility you run on every GL.iNet router you touch, it probably belongs here.

Contributions, bug reports & feature suggestions welcome!

Star ⭐ the repo if you find it useful!

---

## 📜 License

This project is licensed under the **GNU GPL v3.0 License**.
See the [LICENSE](https://www.gnu.org/licenses/gpl-3.0.en.html) file for details.
