**aqara-v1.0.0: the Aqara suite, version 1.0.** The first release of the CommGate for Control4 (Aqara) drivers on their
own release channel: from now on the drivers and the gateway release separately, each with its own version (the
gateway's next release is engine 0.6.0). **Composer version 1000099**, above every earlier release (the last was 50017,
v0.5.0-alpha.17), so Composer updates every installed driver. Load all nine files, then **Refresh Navigators**.

**A structural update.** The parent driver gains three properties (below), so Composer may ask to restart Director
when you update it; if the Control4 app then stays disconnected, power-cycle the controller (INSTALL.md §5). Routine
releases after this one change no driver structure; their notes say when one does.

**Needs:** a gateway on v0.5.0-alpha.15 or later. Engine 0.6.0 adds updating it from its Device Console.

**New: only Aqara devices get children.** The parent adds children for Aqara devices only. A device of another brand
gets no child: the parent lists it under the new **Other Devices** property and logs it once. Another brand's
CommGate driver suite, when there is one, adds it; two suites' parents can share one gateway. Children made before this
release keep working as they are (their **Device Support** still says *Unsupported device (outside Aqara license)*).
The suite's scope line now reads "Devices from other brands are not added."

**New on the parent:**

* **Gateway Compatibility**: says whether the gateway is new enough for these drivers, and which version to update to
  if not (or that it can't tell, for a gateway reporting no version number).
* **Engine Update Available**: on a gateway with engine 0.6.0 or later, says when an engine update is waiting on its
  Device Console (the update is installed there, never from Composer).
* **Other Devices**: the devices of other brands (above).

**Fixed:**

* Pairing a parent again with the same gateway now revokes its previous credential on the gateway, so the gateway
  keeps no stale controller (its console counts them).
* With two parents on one controller, the second one's Home Bridge now says *another CommGate parent on this controller
  runs the Home Bridge (one per controller)* instead of "not enabled".

**Docs:** INSTALL.md §1 now points to the gateway's own guide (GATEWAY-GUIDE.md, in every engine release); §2.4 says
the gateway checks for engine updates once a day from engine 0.6.0, sends no device or usage data in doing so, and the
check can be turned off.

**DriverCentral:** the listing's description gets the new scope line; upload the nine files with Current Driver
Version 1000099.

**Qualified:** every driver tested against the oldest supported gateway (v0.5.0-alpha.15) and the current one, with
no failures; a pre-release build with the same driver structure updated a test controller in place on 2026-12-19 with
no Director restart prompt (the Control4 app stayed connected), and ran the same day on a project with 32 Aqara
devices.

*CommGate is not affiliated with, endorsed by, or certified by the Connectivity Standards Alliance. Matter is a
trademark of the Connectivity Standards Alliance.*
