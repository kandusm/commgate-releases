**engine-v0.6.1: the source offer on every gateway, and `commgate cleanup`.** A small release of the CommGate gateway
(engine and hardware image). No driver changes; any driver suite that works with 0.6.0 works with it.

**Update from the Device Console** (Update → Download and install), or over SSH as before (GATEWAY-GUIDE.md §2).

**New: the operating system's written source offer on every hardware gateway.** A gateway's Raspberry Pi OS packages
come with a written offer for their source code (`/usr/share/doc/commgate/SOURCE_OFFER.txt`). Images before 0.6.0 didn't
carry it; updating such a gateway to 0.6.1 installs it, after checking that the gateway's Raspberry Pi OS base and
packages are exactly the ones in the published package inventory. If they aren't (for example, packages were added by
hand), the update still installs normally and the offer is left as it was; `commgate check` then says why. A gateway
that already has its image's offer keeps it unchanged. The offer's wording now covers every CommGate gateway with that
OS base and those packages, whatever its release.

**New: `commgate cleanup`.** An update over SSH leaves the copied tarball and `SHA256SUMS` in the `support` login's
folder, which that login can't delete. `commgate cleanup` (in the support login) deletes them, and nothing else;
`commgate update` says when there are some.

**Also, `commgate check` on hardware gateways:** the source offer is checked on every hardware gateway, with the reason
when it is missing; the cooling-fan check, which every CommGate product needs, skips only boards listed as fanless by
both their engine ID and their own network address (an in-house board, never a product).

**Qualified:** every engine test and the Aqara drivers against the oldest supported gateway (v0.5.0-alpha.15),
this release and the shipped aqara-v1.0.0, with no failures; installs, updates (over SSH and from the console,
including a rollback and a refused unsigned update) and an update from 0.6.0 on Ubuntu 24.04 and Debian 12; the
hardware image built from the pinned Raspberry Pi OS base with the source offer installed and verified against its
published package inventory, booted with first-boot provisioning, networking with and without a DHCP server, and an
update to this release through the support login, all checks passing.

**Assets:** the two engine tarballs, the hardware image `commgate-0.6.1-rpi-arm64.img.xz` and its package list,
GATEWAY-GUIDE.md, THIRD_PARTY_NOTICES.txt, EULA.txt, ENGINE_LICENSES.txt and SHA256SUMS. The public downloads page also has the corresponding
source of the image's GPL and LGPL packages, with SOURCE_OFFER.txt.

*CommGate is not affiliated with, endorsed by, or certified by the Connectivity Standards Alliance. Matter is a
trademark of the Connectivity Standards Alliance.*
