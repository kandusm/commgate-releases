**engine-v0.6.0: updates from the Device Console.** The first release of the CommGate gateway (engine and hardware
image) on its own release channel: from now on the gateway and the Control4 driver suites release separately, each
with its own version. No driver changes come with it; the Aqara drivers' own release is aqara-v1.0.0.

**Update this gateway once more over SSH** (the way you updated it before: GATEWAY-GUIDE.md §2), then never again: from
0.6.0 on, the Device Console updates it.

**New: Device Console → Update.** Sign in to the console and open **Update**: when a newer engine is available it shows
the version and its release notes, and **Download and install** installs it. The gateway checks the update's
signature and checksum, installs it, keeps the engine ID, pairing code, paired projects and devices, and checks that
the new version starts. If it doesn't, the gateway goes back to the previous version by itself, and the page says so.
Nothing installs by itself. The Aqara parent's **Engine Update Available** property (aqara-v1.0.0) also says when an
update is waiting.

**The update check.** Once a day the gateway asks `automation.commvergent.com` whether a newer engine exists: a plain
request for the public, signed list of releases, with no device or usage data in it. Turn it off on the **Update** page
(a gateway without internet access updates over SSH instead). The gateway still sends no telemetry to CommVergent.

**SSH updates check themselves too.** `commgate update <tarball>` now checks the new version starts, and rolls back if
it doesn't, as the console does.

**Docs:** the gateway has its own guide, **GATEWAY-GUIDE.md**: installing it on your own host, updating it, and what it
sends over the internet. It is in this release, in the tarball and on the gateway (`/opt/commgate/GATEWAY-GUIDE.md`).

**Also:** the console's status page counts *Control4 parents paired* (two driver suites' parents in one project are
two).

**Fixed:** installing on a host whose login shell has a restrictive umask (such as 077 or 027, common on hardened
servers) no longer leaves the engine unable to start; the installer now sets the installed files' permissions itself.

**Fixed:** on a CommGate hardware unit, the 15-minute pairing window after power-on closed within seconds when the
unit had been off for a while: the unit has no battery-backed clock, starts on the time it last saved, and the window
ended as soon as the clock was set from the internet. The window (and the uptime shown in Composer and on the console)
now count from power-on, whatever the clock does. Before this release, open a window with `commgate pair` in the
support login, or power-cycle the unit once more.

**Also, for builders of hardware units:** `commgate check` on a CommGate hardware unit also checks the cooling fan
(present and turning) and that the processor's temperature is plausible.

**Qualified:** every engine test and the Aqara drivers against the oldest supported gateway (v0.5.0-alpha.15) and
this one, with no failures; installs, updates (over SSH and from the console, including a rollback and a refused
unsigned update) and an update from v0.5.0-alpha.17 on Ubuntu 24.04 and Debian 12; on a Raspberry Pi 5, the tarball
on stock Raspberry Pi OS (pairing, discovery, restart, reboot, removal and reinstall) and the hardware image, whose
first boot started about 76 days behind the clock with the pairing window still open, and whose installed files match
the tarball install's.

**Assets:** the two engine tarballs, the hardware image `commgate-0.6.0-rpi-arm64.img.xz` and its package list,
GATEWAY-GUIDE.md, THIRD_PARTY_NOTICES.txt, EULA.txt, ENGINE_LICENSES.txt and SHA256SUMS. The public downloads page also has the corresponding
source of the image's GPL and LGPL packages, with SOURCE_OFFER.txt.

*CommGate is not affiliated with, endorsed by, or certified by the Connectivity Standards Alliance. Matter is a
trademark of the Connectivity Standards Alliance.*
