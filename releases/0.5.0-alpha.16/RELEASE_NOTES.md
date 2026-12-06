**v0.5.0-alpha.16: one thermostat per thermostat.** A pre-release of the drivers, with the engine and hardware image
rebuilt at the same version (no engine changes). Update the drivers: **load all nine files**. The gateway can stay on
alpha.15; an older gateway should be updated too (INSTALL.md §1) for alpha.15's fixes.

**Changed: the Thermostat Hub W200 is one thermostat.** The W200's humidity now shows on its thermostat: the
thermostat child sends the hub's humidity to the thermostat (live in the navigators' detail view) and has a
**Humidity** property and a **HUMIDITY** variable. Any device with a thermostat gets this: its humidity and temperature
sensors fold into the thermostat child. Climate sensors (the W100) and the FP300 keep their children.
**A project that had alpha.15** has a leftover child for the W200's humidity sensor, shown in the app as a second, blank
thermostat (*— —*): after the update its Status says *Shown by … now: delete this device in Composer*. Delete it and
refresh navigators (INSTALL.md §3.5, with the steps); programming on its HUMIDITY variable moves to the thermostat's.

**Changed: no blank properties.** A child hides **Illuminance**, **Temperature**, **Humidity** or **Battery Level**
when its device has no sensor for it (the W200's occupancy sensor shows no light level or battery).

**Docs: the device report.** `sudo commgate devices` on the gateway (the support login on a hardware gateway) is the way
to see every device and endpoint in full. The parent's **Print Device Report** action prints to the Lua tab, which
can't be read for the encrypted dealer drivers: it is for test builds.

**Coming from alpha.14 (DriverCentral):** alpha.15's driver changes come with this release too:

* a new driver file, `commgate_aqara_presence.c4z` (*Aqara Presence Sensor (CommGate)*), for the Presence
  Multi-Sensor FP300: presence, light level, temperature, humidity and battery. An FP300 added before has a motion
  child; replace it (INSTALL.md §3.4);
* new children of Aqara devices are named with "Aqara" in front;
* the W200 needs presence detection turned on in the Aqara Home app for its occupancy sensor;
* the gateway side (update the gateway, INSTALL.md §1): devices come back on their own within about 6 minutes after
  every Thread border router restarts at once (they stayed unreachable for up to 30 minutes), and `commgate devices`.

Details: the alpha.15 release notes.

**Drivers.** Composer version 50016. Load all nine files.

**Qualified:** engine 122/122 and drivers 263 unit + 46/46 integration (with a virtual Thermostat Hub W200:
one thermostat child and one motion child, the humidity live on the thermostat's proxy and Humidity property, the
motion child's empty Illuminance and Battery Level hidden) on macOS and on Ubuntu; the shared checks pass
in fresh Ubuntu 24.04 and Debian 12 LXD containers (105 checks, with a re-run, a reboot and the migration from a pre-v0.4
host). The hardware image passes its boot test in the factory's order (the support login's `commgate update`
included), with its package list identical to alpha.15's (633 packages). The W200's real endpoint layout (aggregator,
thermostat, humidity, occupancy, from `commgate devices` in a test home) is in the unit tests. Not yet seen on a
Director: the W200 as one thermostat with live humidity in Navigator (whether its thermostat picks up the humidity
capability on a driver update), the leftover humidity child's Status, the hidden properties (the post-release checks).

**Assets:** the two engine tarballs, the hardware image `commgate-0.5.0-alpha.16-rpi-arm64.img.xz`, its package list
`commgate-0.5.0-alpha.16-rpi-arm64.packages.tsv`, `commgate-drivers-0.5.0-alpha.16.zip` (the nine .c4z files,
INSTALL.md and THIRD_PARTY_NOTICES), the nine .c4z files, INSTALL.md, documentation.html, THIRD_PARTY_NOTICES,
EULA.txt and SHA256SUMS. The public downloads page also has the corresponding source of the image's GPL and LGPL
packages, with SOURCE_OFFER.txt.

*CommGate is not affiliated with, endorsed by, or certified by the Connectivity Standards Alliance. Matter is a
trademark of the Connectivity Standards Alliance.*
