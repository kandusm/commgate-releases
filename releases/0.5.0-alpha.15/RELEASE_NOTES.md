**v0.5.0-alpha.15: the Aqara suite, complete.** A pre-release. Every Aqara model in the program is now verified on
real hardware, with a new presence sensor driver for the Presence Multi-Sensor FP300. Install and upgrade the gateway
as before (INSTALL.md §1): an earlier alpha upgrades in place, keeping paired projects, devices and
the engine ID. Then update the drivers: **load all nine files**, one of them new (`commgate_aqara_presence.c4z`).

**New: Aqara Presence Sensor (CommGate)** (`commgate_aqara_presence.c4z`), for the Presence Multi-Sensor FP300:
presence on Control4's Motion Sensor item (as the motion sensor driver), and its light level, temperature, humidity and
battery as properties and variables (**PRESENCE**, **ILLUMINANCE**, **TEMPERATURE_F**, **TEMPERATURE_C**, **HUMIDITY**,
**BATTERY_LEVEL**). A device whose occupancy sensor comes with temperature or humidity sensors gets it; the Motion and
Light Sensor P2 keeps the motion driver. **An FP300 added before this release has a motion child**: it keeps working,
and the parent's **Child Devices** says to replace it. Delete it in Composer and run **Create Child Devices**
(INSTALL.md §3.4); programming that used it is rebuilt by hand.

**New: Thermostat Hub W200 humidity.** The W200's humidity sensor gets a child of its own, the Aqara Climate Sensor in
humidity-only mode (before, it was folded into the thermostat, which shows no humidity). On a project that already has
the W200, run **Create Child Devices** after the update. The W200 ships with presence detection off: turn it on in the
Aqara Home app for its occupancy sensor.

**Fixed: devices stayed unreachable after the home's border routers restarted.** When every Thread border router
restarts at once (all the HomePods and Apple TVs, after a power cut that spares the gateway), they come back with a
new network prefix, and the gateway kept sending from its address on the old one, which the routers no longer
answer, until that address expired (up to 30 minutes; restarting the gateway didn't help). The gateway now notices the
stale address within about 5 minutes of the routers' return and stops using it; the devices come back on their own a
minute later. Found in a test home on 2026-12-06.

**New: device report.** The parent's **Print Device Report** action prints every list (children, pending, removed,
unsupported, other parents', other brands) and every endpoint the gateway reports, untruncated, to its Lua tab.
Composer cuts the list properties short. On the gateway, `sudo commgate devices [--json]` prints the gateway's side;
a hardware gateway's support login can run it.

**Changed: child names.** New children of Aqara devices are named with "Aqara" in front when the device's product
name lacks it (*Aqara Thermostat Hub W200 #2*). Existing children keep their names.

**Supported models** (each driver's Documentation tab): verified Thermostat Hub W200
(thermostat, occupancy; humidity from this release), Multi-State Sensor P100 (open/closed on the contact driver; its
door mode covers swinging doors and windows only: for sliding doors and drawers use the Door and Window Sensor P2;
vibration and tilt aren't exposed over Matter) and Presence Multi-Sensor FP300 (presence, light level, battery;
temperature and humidity from this release), beside the models verified in alpha.14.

**Docs: no Apple border router needed.** An Aqara hub with Thread, such as the W200, is the home's Thread border
router: add Aqara devices with the Aqara Home app and share them to the gateway (INSTALL.md §3.3, with the Aqara app's
exact share steps). Verified with every Apple border router powered off: the FP300 and P100 on the W200's network
stayed fully controllable from Control4. A device stays on the network of the app that added it.

**Drivers.** Composer version 50015. Load all nine files.

**Qualified:** engine 122/122 and drivers 257 unit + 46/46 integration (with a virtual FP300: the presence child's
readings, and Print Device Report) on macOS and Ubuntu; the shared checks pass in fresh Ubuntu 24.04
and Debian 12 LXD containers (105 checks, with a re-run, a reboot and the migration from a pre-v0.4 host). The source
self-healing: its address-label request applied, refused (a non-ULA prefix) and cleared through the installed root
helper in the Ubuntu container, and the source switch shown on a real kernel (`ip route get` picks the old address
without the labels, the fresh one with them); the 2026-12-06 outage replayed in the tests heals at 15:34 instead of
15:48. The hardware image passes its boot test in the factory's order (the support login's `commgate update`
included; the container's sshd needed its usual restart after the update), with its package list identical to
alpha.14's (633 packages). In a test home before this release, with the alpha.14 drivers: the P100's
open/close on the contact driver; the FP300's presence, light level and battery on a motion child; the W200 as the
only border router for the FP300 and P100 (every Apple border router off); and the outage above, diagnosed on its
gateway. Not yet seen on a Director: the presence child, the W200's humidity child, Print Device Report, and
the self-healing on a real border-router restart (the post-release checks).

**Assets:** the two engine tarballs, the hardware image `commgate-0.5.0-alpha.15-rpi-arm64.img.xz`, its package list
`commgate-0.5.0-alpha.15-rpi-arm64.packages.tsv`, `commgate-drivers-0.5.0-alpha.15.zip` (the nine .c4z files,
INSTALL.md and THIRD_PARTY_NOTICES), the nine .c4z files, INSTALL.md, documentation.html, THIRD_PARTY_NOTICES,
EULA.txt and SHA256SUMS. The public downloads page also has the corresponding source of the image's GPL and LGPL
packages, with SOURCE_OFFER.txt.

*CommGate is not affiliated with, endorsed by, or certified by the Connectivity Standards Alliance. Matter is a
trademark of the Connectivity Standards Alliance.*
