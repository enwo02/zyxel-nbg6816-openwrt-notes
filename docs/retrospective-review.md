# Retrospective claim review

| Original section | Cross-check and correction |
|---|---|
| 1–2 | Board, NOR, switch and eMMC corroborated by source/artifacts. Console configuration is known from DTS and shim; physical UART and board markings remain open. Prototype 5 GHz went further than the original summary. |
| 3 | The original contiguous 32 MiB layout agrees with DTS. The Mac copy is a concatenated NOR plus selected splits, alongside eMMC user and boot-area copies. Full device-specific hashes stay local. |
| 4 | Stock kernel and Zloader header values are confirmed by binary inspection. Both vendor geometries are distinct. The vendor sample version is AAWB.6 and the vendor/header checksum algorithm was recovered. |
| 5 | CRC and dispatch instructions confirmed from assembly. 3,498 chunks is a report for an earlier run; actual v0.2.0 images have 4,674 and 1,882 chunks. |
| 6 | Source confirms DSA, 24 MHz SPI and SDCC1 mux. The Downloads DTS is earlier, at 25 MHz. The archived experimental branch is parked at the persistent baseline; the PCIe0 change is on the WireGuard-named branch. |
| 7–8 | Persistent root is direct whole-device ext4. Recovered rootfs artifact is a tar archive. The ath10k restoration path is known. Exact first-install formatting commands and repeatable performance results remain open. |
| 9 | The upstream-based Linux 6.12 port and original tag are present. QCSAPI legacy runtime is a separate component. Firmware file size and declared uImage payload are different. |
| 10–11 | BDA field widths, codes, pointer at 0xac, and later driver ordering are available. The DMA path validates the translated address against the mask. Later tags report real 5 GHz traffic after earlier failures. |
| 12 | v0.1.0 has an original OpenWrt tag and build config. v0.2.0 has verified image hashes and a recovered manifest, feed pins and candidate checkout. Build revision reconciliation is open. |
| 13 | Historical deployment records and dashboard source supply monitoring and controls details. No new live networking or ad-block tests were run for the archive. |
| 14–15 | Retain recovery workflow and evidence gates. Serial electrical settings, exact WPS timing, first-install action transcript and second-unit recovery remain open. |
| 16–17 | Many priority inputs were recovered. Template regeneration, source-to-artifact closure, complete sanitized logs and redistribution clearance are still required. |

See [source refs](source-references.md#openwrt), [experiments](experiments.md), and the [release inventory](releases.md) for artifact-level details.
