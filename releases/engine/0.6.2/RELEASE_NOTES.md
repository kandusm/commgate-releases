**engine-v0.6.2: a crash fix for `commgate devices`.** A minimal patch release of the CommGate gateway (engine and
hardware image). No driver or protocol changes; any driver suite that works with 0.6.0 works with it.

**Update from the Device Console** (Update → Download and install), or over SSH as before (GATEWAY-GUIDE.md §2).

**Fixed: `commgate devices` could stop the engine.** When a commissioned device carries a 64-bit attribute outside its
root endpoint (the first seen in the field: a thermostat with a second network interface on its own endpoint), the
`commgate devices` report crashed the engine while writing its reply; the engine restarted by itself and no data was
lost, but the report never printed. The reply is now written with the same 64-bit-safe serializer the rest of the
gateway uses, and an unserializable reply answers with an error instead of stopping the engine.

**Also, `commgate check`:** the label's recorded network address (MAC) is now compared against the gateway's live
interfaces, not just checked for shape — after a hardware repair that swaps the board, the label keeps the old
board's address until the next engine update rewrites it, and the check now says so instead of passing.

**Qualified:** every engine test and the Aqara drivers against the oldest supported gateway (v0.5.0-alpha.15),
this release and the shipped aqara-v1.0.0, with no failures, the fixed crash covered by a regression test; installs,
updates (over SSH and from the console, including a rollback and a refused unsigned update) and an update from 0.6.1
on Ubuntu 24.04 and Debian 12; the hardware image built from the pinned Raspberry Pi OS base with the source offer
installed and verified against its published package inventory, booted with first-boot provisioning, networking with
and without a DHCP server, and an update to this release through the support login, all checks passing.

**Assets:** the two engine tarballs, the hardware image `commgate-0.6.2-rpi-arm64.img.xz` and its package list,
GATEWAY-GUIDE.md, THIRD_PARTY_NOTICES.txt, EULA.txt, ENGINE_LICENSES.txt and SHA256SUMS. The public downloads page also has the corresponding
source of the image's GPL and LGPL packages, with SOURCE_OFFER.txt.

*CommGate is not affiliated with, endorsed by, or certified by the Connectivity Standards Alliance. Matter is a
trademark of the Connectivity Standards Alliance.*
