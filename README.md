# TP-Link Archer XR500v — OpenWrt community port

Experimental OpenWrt work for the **Archer XR500v v1**, built around the
**EcoNet EN7526G / EN751221 family**: GPON Internet, Wi-Fi acceleration and
two analog telephone ports in one router.

[OpenWrt wiki and photos](https://openwrt.org/inbox/toh/tp-link/archer_xr500v_v1) ·
[Latest release (`v2026.12.26`)](https://github.com/Cris7015/xr500v-openwrt/releases/tag/v2026.12.26) ·
[Full build tree](https://github.com/Cris7015/openwrt/tree/xr500v-release-20261226) ·
[Review snapshot and tests](integrations/matheus/) ·
[Historical documentation](docs/Home.md)

> **Security:** every release before `v2026.12.26` has a web server bug that can be
> attacked without logging in, and an IPv6 bypass of the input firewall. Please
> upgrade. If you cannot do it today, do not expose LuCI, and leave IPv6 off on the WAN.

**Development status — 27 December 2026:** this is a community project, not
official XR500v support in OpenWrt release images. The latest release,
[`v2026.12.26`](https://github.com/Cris7015/xr500v-openwrt/releases/tag/v2026.12.26),
runs **Linux 6.18.71** on the `airoha_en7523` tree and targets routers on the
**U-Boot + UBI** layout. Units still on stock firmware or the OEM bootloader
start with [`v2026.10.07`](https://github.com/Cris7015/xr500v-openwrt/releases/tag/v2026.10.07)
(the last release with an OEM-bootloader image and the no-UART migration tool),
migrate to U-Boot + UBI, and then `sysupgrade` to `v2026.12.26`. Full buildable
sources live in
[`Cris7015/openwrt` (`xr500v-release-20261226`)](https://github.com/Cris7015/openwrt/tree/xr500v-release-20261226);
the `integrations/` directory in this repository is an earlier review snapshot.

## Results in the current builds

These results describe the developer's local builds on the `airoha_en7523`
tree, not every image available in Releases.

| Area | Exercised locally |
| --- | --- |
| Boot and persistence | Cold boot from NAND on U-Boot + UBI, UBI bad-block reservation, persistent configuration and board-specific `sysupgrade` |
| GPON | O5, G.984.3/G.988-audited PLOAM and OMCI, PPPoE without a warm handoff from stock, upstream FIFO resync recovery, and laser shutdown on reboot/halt/power-off |
| Hardware bridge mode | Optional bridged ONU mode (`bridger` + PPE L2 offload) passing PON VLANs to a downstream router doing PPPoE |
| Ethernet | Four Gigabit LAN ports through cascaded MT7530 switches, with switch flow control (pause) enabled |
| Wi-Fi | 2.4 GHz and 5 GHz APs with WHNAT CPU/PPE handoff (opt-in via `whnat.main.enabled=1`) |
| USB and panel | USB storage (vfat, exFAT, ext4), phone tethering (RNDIS, CDC-NCM), buttons and front-panel LEDs, including PON/LOS |
| Telephony | Two-way operator and local SIP calls on the FXS ports, ring/hook control, caller ID, tones, 40 ms hardware-referenced echo cancellation and mild denoise |
| LuCI | Native status, OMCI and Fiber health panel (history graphs, event log, alerts, on-demand optical eye monitor), audio configuration and SIP account pages |

On the developer's unit (Movistar Argentina GPON, Huawei OLT), the test build of
`v2026.12.26` (the same build with an older version number) carried the house's
line for more than **33 hours** with no kernel warning and the fiber link and the
WAN up since boot. Selected local throughput runs measured
approximately **694/697 Mbit/s** routed wired against a ~25 ms server
(**~710/700 Mbit/s** against a local server), up to **~720/690 Mbit/s** through
the hardware bridge to a downstream router (~85 % XR500v CPU idle;
**602/594 Mbit/s** on the `v2026.12.26` test build, limited by a 650/650
downstream shaper),
and **~670/550 Mbit/s** over 5 GHz Wi-Fi (80 MHz, lab builds with the shipped
`/etc/modules.d/xr500v-wifi` settings). These are observations on one line,
not guaranteed performance across all ISPs or OLTs. See also the earlier
[validation scope and limitations](integrations/matheus/VALIDATION.md).

Since `v2026.12.26`, `apk upgrade` is safe and LuCI's **System → Software** page
installs packages again: the packages of the image are pinned to their versions.

Still open: hardware bridge mode has not been tested on other ISPs or VLAN
layouts; laser shutdown has not been
verified with an optical meter; in-call IVR and emergency calling are not
validated; and the remaining ports to current upstream APIs, including the
[ALSA/ASoC and SLIC refactor](integrations/matheus/focused/ASOC-PLAN.md),
remain open.

## Start here

- **Upgrade on U-Boot (`v2026.12.26`):** if your router already runs the
  U-Boot + UBI layout (`v2026.11.24`, `v2026.11.09`, `v2026.10.07`, or the
  September U-Boot lane), read the
  [`v2026.12.26` notes](https://github.com/Cris7015/xr500v-openwrt/releases/tag/v2026.12.26)
  and `sysupgrade` with the `...-squashfs-sysupgrade.bin` image.
- **First install from stock firmware or the OEM bootloader:** read the
  [`v2026.10.07` notes](https://github.com/Cris7015/xr500v-openwrt/releases/tag/v2026.10.07)
  and match your board, bootloader and BMT variant first. A newer tag does not
  mean an image is compatible with every XR500v; units with the December 2019
  Bootbase and `bmt pool size: 81` are only covered by the August variant below.
  The pool size depends on the unit's NAND, not on the bootloader
  ([chapter 3](docs/03-boot-partitions-flashing.md)).
- **Move to U-Boot (one-way):** the
  [U-Boot + UBI migration guide](docs/12-uboot-ubi-migration.md) covers the
  migration from OpenWrt without a UART, the UART method, the BootROM rescue
  and the UBI/FIT layout the current releases run. After migrating via
  `v2026.10.07`, `sysupgrade` to `v2026.12.26`.
- **Build from source:** clone
  [`Cris7015/openwrt` branch `xr500v-release-20261226`](https://github.com/Cris7015/openwrt/tree/xr500v-release-20261226)
  and follow **Sources** in the `v2026.12.26` notes: three patch sets go into the
  feeds by hand before `cp xr500v-release.seed .config && make defconfig && make`.
  The notes also explain how to use the host's clang 19 instead of building LLVM
  for `bridger`.
- **Review older snapshots or historical docs:** see the earlier
  [review snapshot](integrations/matheus/) and
  [focused submissions](integrations/matheus/focused/) (its reference DTS
  leaves optical service disabled), plus the
  [archived README and build instructions](docs/README-history-before-2026-09-08.md)
  and [historical subsystem documentation](docs/Home.md) for the older
  cjdelisle-based overlay.

**Important:** the
[August Bootbase 2019 / BMT81 release](https://github.com/Cris7015/xr500v-openwrt/releases/tag/v2026.08.28-bootbase2019-bmt81)
is revision-specific and **does not support GPON**. It is not an image of the
newer local integration. Confirm your recovery procedure before writing flash;
do not mix images, modules or instructions from different variants.

## Hardware

- **Tested SoC:** EcoNet EN7526G, in the EN751221 software family; MIPS 34Kc, big-endian.
  Identified using the manufacturer's package-code rule, not a visible chip marking.
- **Memory:** 256 MiB RAM and 128 MiB SPI-NAND; bootloader/BMT variants exist.
- **Networking:** four Gigabit LAN ports, cascaded MT7530 switches, GPON WAN.
- **Radios:** MT7603 (2.4 GHz) and MT7662 (5 GHz). The package on the board is
  marked MT7592N; the stock firmware also drives it with its MT7603 driver
  (`TCSUPPORT_WLAN_MT7592` → `mt7603eap.ko`).
- **Peripherals:** USB 2.0 and two FXS ports on a dual-channel Le9642 SLIC.

A matching SoC does not make another router compatible with XR500v firmware.
SLIC power profiles are board-specific; see
[provenance and electrical limits](integrations/matheus/PROVENANCE.md).

## Help move it forward

Useful contributions include tests on a matching XR500v revision, reproducible
bug reports and small driver or documentation patches. Report the board/build
revision, steps and relevant log excerpts in
[Issues](https://github.com/Cris7015/xr500v-openwrt/issues).

The [focused contribution index](integrations/matheus/focused/) separates board
basics and the PPE multicast fix from the remaining NAND, WHNAT, aging and
PCM/SLIC work. Other EcoNet devices may benefit from individual driver changes;
the firmware images and electrical settings are not interchangeable.

## Credits

This work builds on [Matheus / Sirherobrine23's Airoha trees](https://sirherobrine23.com.br/airoha),
[merbanan's contributions](https://github.com/merbanan),
[Caleb DeLisle's OpenWrt work](https://github.com/cjdelisle/openwrt), and the
OpenWrt/Linux community. See the [provenance notes](integrations/matheus/PROVENANCE.md)
and the notices in each source file.
