**v0.5.0-alpha.14: the Aqara driver suite.** A pre-release. The Control4 drivers become **CommGate for Control4
(Aqara)**: renamed, scoped to Aqara devices, with a new climate sensor driver. Install and upgrade the gateway as before
(INSTALL.md §1): an earlier alpha upgrades in place, keeping paired projects, devices and the engine
ID. **The drivers are new files**: a project on the earlier drivers swaps them by hand (INSTALL.md §5, *A project on
the drivers from before v0.5.0-alpha.14*); its devices stay on the gateway.

**New: the Aqara suite (drivers).**
* **Renamed drivers.** Composer names and files:

  | Composer name | File |
  |---|---|
  | CommGate Gateway (Aqara) | `commgate_aqara.c4z` |
  | Aqara Lighting (CommGate) | `commgate_aqara_light.c4z` |
  | Aqara Switches & Dimmers (CommGate) | `commgate_aqara_switch.c4z` |
  | Aqara Contact Sensor (CommGate) | `commgate_aqara_contact.c4z` |
  | Aqara Motion & Light Sensor (CommGate) | `commgate_aqara_motion.c4z` |
  | Aqara Smart Lock (CommGate) | `commgate_aqara_lock.c4z` |
  | Aqara Thermostat (CommGate) | `commgate_aqara_thermostat.c4z` |
  | Aqara Climate Sensor (CommGate) | `commgate_aqara_climate.c4z` |

  Colour and tunable-white bulbs get the Lighting driver; on/off and dimmable loads (the H2 switches' and dimmers'
  relays) the Switches & Dimmers driver. The licensed parent file, which DriverCentral's client reports, is now
  `commgate_aqara.c4z`.
* **Aqara Climate Sensor (W100):** temperature and humidity in the navigators (a thermostat with no setpoints), on the
  proxy's Temperature and Humidity connections (a thermostat's remote sensor input can use them), and as variables for
  programming; battery level as a property and variable (the app shows no battery for a thermostat: the proxy has none). Its buttons
  and display aren't exposed yet (listed under **Unsupported Devices**).
* **Light level on the motion sensor:** the Motion and Light Sensor P2's illuminance, in lux, as the **ILLUMINANCE**
  variable and the **Illuminance** property.
* **Battery level** on the contact, motion and climate sensors and the lock (**BATTERY_LEVEL** variable, **Battery
  Level** property): the percentage when the device reports one, otherwise its charge level (Normal, Warning,
  Critical). The lock's status in the app stays normal / warning / critical (all Control4's lock proxy takes). Variables for programming: ILLUMINANCE; TEMPERATURE_F, TEMPERATURE_C, HUMIDITY; BATTERY_LEVEL.
* **Supported models** in each driver's documentation (Composer's Documentation tab):
  verified Door and Window Sensor P2, Motion and Light Sensor P2, LED Bulb T2 (E26), LED Strip T2, Dimmer Switch H2 (US), Light
  Switch H2 (US, 1 button), Climate Sensor W100, Smart Lock U400 (calibration pending); supported Light Switch H2 (US, 2
  and 4 buttons) and Smart Lock U300; Thermostat Hub W200, Multi-State Sensor P100 and Presence Multi-Sensor FP300 in verification.
* **Devices from other brands keep working, flagged:** the driver's **Device Support** property and the parent's
  **Unsupported Brand Devices** say *Unsupported device (outside Aqara license)*. This driver suite is licensed for
  use with supported Aqara devices. Each additional brand is a separately licensed driver suite. Devices from other
  brands are flagged as unsupported.
* **No blind or fan driver** in the Aqara suite: a window covering or a fan is listed under **Unsupported Devices**
  (*no driver in this suite*) and gets no child.
* A device's battery, light-sensor and humidity endpoints are part of its one child (the parent's **Child Devices**
  names them) instead of being listed as unsupported.
* Every driver's documentation ends with the trademark line: *Aqara is a trademark of Lumi United Technology Co., Ltd.
  CommGate is independently developed by CommVergent Automation LLC and is not affiliated with, sponsored by, or
  endorsed by Aqara.*

**Changed: how devices are added.** The supported flow is now: add the device to the smart-home app that owns the
home's Thread border router (Apple Home, Aqara Home, …), turn on its pairing mode there, and enter that setup code on
the gateway's phone page (**Open Mobile Commissioning**) or in **Setup Code** (INSTALL.md §3, with per-app steps in
§3.3). The gateway doesn't set up factory-fresh devices itself.

**New: engine.** Each device in the LAN API carries its node's vendor and product (`vendorId`, `productId`,
`vendorName`, `productName`).

**Drivers.** Composer version 50014. Load all eight new files. (There is no v0.5.0-alpha.13 release: 50013 was used by pre-release test builds.)

**Qualified:** engine 110/110 and drivers 249 unit + 44/44 integration on macOS and Ubuntu; the
shared checks pass in fresh Ubuntu 24.04 and Debian 12 LXD containers (with a re-run, a reboot and the migration from
a pre-v0.4 host); the hardware image passes its boot test in the factory's order, with its package list identical to
alpha.12's (633 packages). Live on two Control4 projects (2026-11-29/30) with pre-release test drivers
(the same code but for the battery change below): both swapped to the new drivers, paired
encrypted and licensed (an existing licence carried to the new file name); the Climate Sensor
W100's temperature, humidity and battery in the driver's properties, and its thermostat view in Navigator; the Motion and Light
Sensor P2's illuminance; the Smart Lock U400, Door and Window Sensor P2 and LED Strip T2 added through Apple Home
sharing; Eve Energy and Tapo flagged *Unsupported device (outside Aqara license)* and still switching; virtual blind
and fan devices creating no child. A hardware unit (Raspberry Pi 5) ran a pre-release engine, which differs from
this one only in the printed card's and phone page's wording. The Battery Level rule (percentage first) was found on
the U400 and is checked by the unit tests; it hasn't been seen on a Director yet.

**Assets:** the two engine tarballs, the hardware image `commgate-0.5.0-alpha.14-rpi-arm64.img.xz`, its package list
`commgate-0.5.0-alpha.14-rpi-arm64.packages.tsv`, `commgate-drivers-0.5.0-alpha.14.zip` (the eight .c4z files,
INSTALL.md and THIRD_PARTY_NOTICES), the eight .c4z files, INSTALL.md, documentation.html, THIRD_PARTY_NOTICES,
EULA.txt and SHA256SUMS. The public downloads page also has the corresponding source of the image's GPL and LGPL
packages, with SOURCE_OFFER.txt.

*CommGate is not affiliated with, endorsed by, or certified by the Connectivity Standards Alliance. Matter is a
trademark of the Connectivity Standards Alliance.*
