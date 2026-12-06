**v0.5.0-alpha.17: Control4 scheduling for thermostats.** A pre-release of the drivers, with the engine and hardware
image rebuilt at the same version (no engine changes). Update the drivers: **load all nine files**, then **Refresh
Navigators**. The gateway can stay on alpha.15 or later; an older gateway should be updated too (INSTALL.md §1).

**New: presets and the schedule on the thermostat.** The thermostat child uses Control4's own presets and scheduling:
in the app, the thermostat has **Presets** and a **Schedule**, as other Control4 thermostats do. A preset holds a heat
setpoint, a cool setpoint and an HVAC mode, within the thermostat's own limits and modes. The schedule runs on the
controller; at each event the driver sends that preset's mode and setpoints to the thermostat over Matter, and a
preset picked by hand goes the same way. The **PRESET** variable and the app show a preset once the thermostat has
taken it. A preset the schedule fires while the thermostat is offline is held and applied when it is back; a
reconnect applies nothing else. Existing thermostat children get this with the driver update (INSTALL.md §3.6).

**One scheduler per thermostat.** When you use Control4's schedule, leave the thermostat's own schedule empty: for the
Thermostat Hub W200, no *Smart Schedules* in the Aqara Home app. Two schedulers overwrite each other's setpoints.

**Docs: two field notes** (INSTALL.md §5). The sun or droplet with a temperature and humidity at the top of the app
(such as 72° / 27%) is the navigator's outdoor weather, not a reading from these drivers. If the Control4 app won't
reconnect after a driver update, and force-quitting it and Refresh Navigators don't help, power-cycle the controller.

**Verified on a Director since alpha.16:** the W200's humidity on its thermostat, live (44 %, matching the hub's
display), appearing after the driver update without re-adding the device.

**Coming from alpha.14 (DriverCentral):** this release carries alpha.15's and alpha.16's driver changes too:

* a new driver file, `commgate_aqara_presence.c4z` (*Aqara Presence Sensor (CommGate)*), for the Presence
  Multi-Sensor FP300: presence, light level, temperature, humidity and battery. An FP300 added before has a motion
  child; replace it (INSTALL.md §3.4);
* the Thermostat Hub W200 is one thermostat, with the hub's humidity on it (a **Humidity** property and a
  **HUMIDITY** variable); it needs presence detection turned on in the Aqara Home app for its occupancy sensor;
* new children of Aqara devices are named with "Aqara" in front;
* a child hides **Illuminance**, **Temperature**, **Humidity** or **Battery Level** when its device has no sensor for it;
* `sudo commgate devices` on the gateway shows every device and endpoint in full (the parent's Print Device Report
  prints to the Lua tab, which can't be read for the encrypted dealer drivers);
* the gateway side (update the gateway, INSTALL.md §1): devices come back on their own within about 6 minutes after
  every Thread border router restarts at once (they stayed unreachable for up to 30 minutes).

Details: the alpha.15 and alpha.16 release notes. A project that had alpha.15 (not one coming from
alpha.14) has a leftover W200 humidity child to delete (INSTALL.md §3.5).

**Drivers.** Composer version 50017. Load all nine files.

**Qualified:** engine 122/122 and drivers 272 unit + 47/47 integration on macOS and on Ubuntu. The
integration run includes the presets on a virtual Thermostat Hub W200, against the real engine and a matter.js device:
the preset list, a scheduled preset (SET_EVENT) landing on the device as mode and both setpoints with PRESET_CHANGED
after, a preset picked by hand, and a preset fired while the device was offline, held and applied once it was back. The
shared checks pass in fresh Ubuntu 24.04 and Debian 12 LXD containers (105 checks, with a re-run, a reboot and the
migration from a pre-v0.4 host). The hardware image passes its boot test in the factory's order (the support login's
`commgate update` included), with its package list identical to alpha.16's (633 packages). The preset payload's shape
comes from open-source drivers, not Snap One's documentation. Not yet seen on a
Director: the Presets button and Schedule tab in Navigator, and a scheduled preset reaching the real W200 (the
post-release checks).

**Assets:** the two engine tarballs, the hardware image `commgate-0.5.0-alpha.17-rpi-arm64.img.xz`, its package list
`commgate-0.5.0-alpha.17-rpi-arm64.packages.tsv`, `commgate-drivers-0.5.0-alpha.17.zip` (the nine .c4z files,
INSTALL.md and THIRD_PARTY_NOTICES), the nine .c4z files, INSTALL.md, documentation.html, THIRD_PARTY_NOTICES,
EULA.txt and SHA256SUMS. The public downloads page also has the corresponding source of the image's GPL and LGPL
packages, with SOURCE_OFFER.txt.

*CommGate is not affiliated with, endorsed by, or certified by the Connectivity Standards Alliance. Matter is a
trademark of the Connectivity Standards Alliance.*
