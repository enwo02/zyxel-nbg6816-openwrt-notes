# NBG6816 technical record

## Baseline and evidence

The original unit used an IPQ8064, 512 MB nominal RAM, a QCA8337 switch, 32 MiB SPI NOR, and a nominal 4 GB eMMC. The 2.4 GHz driver used ath10k and the QCA988X/hw2.0 firmware path. The Quantenna Topaz-family 5 GHz subsystem is a separate PCIe endpoint. Stock U-Boot and WPS/TFTP recovery were retained. A custom RAS image repurposed the stock Linux and filesystem partitions for a small shim and a larger kernel. Persistent OpenWrt used ext4 directly on the eMMC user device.

| Historical line | Evidence |
|---|---|
| OpenWrt v0.1.0 | Maintainer source tag points at `32d31143299ca95e655fce35bff586b8c40209cb`. Original hardware tests reported eMMC persistence, Ethernet and 2.4 GHz. |
| OpenWrt v0.2.0 | OpenWrt 25.12.6, `ipq806x/generic`, Linux 6.12.112. Both released RAS wrappers were reproduced from the saved uImages and template. The checkout tip was `7015213d2ef759f2046c4c18a67cc72b105f4272` and the recorded image identifier was `r33311-981c978eff`. Their exact provenance relationship remains open. |
| Quantenna v0.2.9 | Local diagnostic tip `d4964988a1589e997d26a6c9aab0919b87248107`. Original tags record background operation, controlled DMA shutdown, Wi-Fi association, DHCP and internet traffic. There is no production qualification. |

Public upstream starting points are [OpenWrt v25.12.6](https://github.com/openwrt/openwrt/tree/v25.12.6) and the [qdpc-host source project](https://github.com/zhangjingye03/qdpc-host) at upstream commit `330ea08c39cd4512401cdde3f32022f210f08140`. The upstream qdpc repository also carries binary blobs. Use the source for comparison and obtain device firmware from your own authorized copy. The local port and diagnostic commits in the table identify the maintainer’s separate archive.

## Bring-up: reuse the board fixes

| Problem | Finding |
|---|---|
| Switch integration | MDIO switch address `0x10`. Port 0 connects to GMAC1 over RGMII with 1 ns TX and RX delays. Port 6 connects to GMAC2 over SGMII with PLL enabled. Both CPU links are fixed 1 Gbit/s full duplex. Ports 1–4 are LAN and port 5 is WAN. |
| Missing SPI NOR | GSBI5 SPI chip select uses active-low GPIO20. Reducing the maximum SPI clock from 25 MHz to 24 MHz recovered probe and the eleven regions. Exact electrical cause was unverified. |
| Missing eMMC | SDCC1 needs the GPIO38–47 mux with an 8-bit bus. Data and command use 10 mA drive with pull-ups. GPIO42 is the clock, 16 mA with pull-down. The working configuration caps the clock at 48 MHz. Tested product ID was `004G90`. |
| Booting persistent root | Early kernel support for SDCC1/MMC and ext4 is required. The working command line specified `root=/dev/mmcblk0 rootfstype=ext4 rootwait rw`. Preserve boot0/boot1 and keep unit-specific data private. |
| 2.4 GHz after firmware transition | The known-good `board.bin` and `firmware-2.bin` were restored under `/lib/firmware/ath10k/QCA988X/hw2.0/`. Check exact radio and calibration provenance before substituting files. |
| Serial access | The source selects GSBI4 and the Linux initramfs console uses `ttyMSM0,115200n8`. PCB header orientation, pin order, voltage and bootloader console settings were unverified. GPIO54 is Reset and GPIO65 is WPS, both active low. |

## NOR, RAS and kernel handoff

The tested layout is contiguous in SPI NOR. Verify against the target unit before using any device nodes.

| Region | Start | Size |
|---|---:|---:|
| SBL | 0x000000 | 0x100000 |
| RPM | 0x100000 | 0x040000 |
| U-Boot | 0x140000 | 0x080000 |
| env | 0x1c0000 | 0x010000 |
| ART | 0x1d0000 | 0x010000 |
| HLOS | 0x1e0000 | 0x200000 |
| dualflag | 0x3e0000 | 0x010000 |
| header | 0x3f0000 | 0x010000 |
| romd | 0x400000 | 0x100000 |
| rootfs_data | 0x500000 | 0x100000 |
| rootfs | 0x600000 | 0x1a00000 |

RAS file layout is a 64 KiB header, then root component, then HLOS component. Big-endian 32-bit root checksum and length are at `0x00` and `0x04`. The version occupies `0x08..0x27`, the header checksum is at `0x28`, the eight-byte product field begins at `0x2c`, and HLOS checksum and length are at `0x6c` and `0x70`. Sum the bytes including padding and fold carries into 16 bits. For the header check, sum the first `0x800` bytes after substituting the four bytes at `0x00` into `0x28`. Legacy uImage header and payload CRC32 are separate checks. The vendor AAWB.6 sample used component lengths `0x1731000` and `0x1a1000`. The reconstructed AAWB.0 sample used `0x1621800` and `0x1a2000`.

The shim is an ARM standalone uImage under HLOS and enters at `0x46000000`. The OpenWrt payload occupies the old rootfs partition. The shim reads 2 KiB blocks through the stock interface and verifies first-block and whole-image CRC32 after relocating the image to `0x48000000`. U-Boot then boots that uImage, whose Linux load and entry are `0x42208000`. The appended board DTB and `nbg6816_shim=1` command-line marker distinguish the port. The released v0.2.0 initramfs and persistent wrappers copied 4,674 and 1,882 chunks. A particular stock ABI and template were proven. An independently regenerated template remains open.

The WPS recovery boot requested `ras.bin` at host `192.168.1.99` from router `192.168.1.1`, initially on UDP 69. Test on isolated wired Ethernet. Actual button timing and second-unit recovery remain unverified. Recovery can program NOR even when the kernel boots an initramfs. Successful transfer is only one checkpoint. Preserve your unit's original NOR, calibration and eMMC independently and avoid generic sysupgrade for this boot layout.

## Quantenna 5 GHz: resume at the prototype data path

The endpoint enumerated as `1bb5:0008`. The tested BAR0 and BAR2 windows started at `0x08000000` and `0x08020000` and were each 64 KiB. Read allocated BARs from PCI resource metadata on each test machine. BAR0 exposes system control and BAR2 begins at the shared BDA. Read-only inspection with `lspci -nn` and sysfs resource data can confirm compatible enumeration before any DMA work.

| BAR2 offset | Meaning |
|---|---|
| 0x00, 0x02 | 16-bit length and version |
| 0x04 | Boot state |
| 0x08, 0x0c, 0x10 | DMA mask, translation offset, flags |
| 0x14, 0x18 | Image block address and length |
| 0x1c, 0x20, 0x24 | IRQ/status and MSI fields |
| 0x98, 0x9c | RX descriptor base and count |
| 0xa0, 0xa4 | TX descriptor base and count |
| 0xa8–0xaa | Endpoint link, host link and host MSI enable bytes |
| 0xac, 0xb0 | Next-packet storage pointer and first request structure |

The later host diagnostic confirmed little-endian agreement, set translation offset `0xbe000000`, and verified mask `0xbfffffff`. It used DMA API mappings in the host interval `0x42000000..0x5fbfffff` and computed a 32-bit endpoint address by addition. It rejected out-of-mask ranges. The observed example `0x47800000 → 0x05800000` is a test observation. It is unsuitable as a fixed DMA allocation.

The recorded host-to-endpoint sequence was `HOST_RDY 0x07 → TARGET_RDY 0x11`, `TARGET_BOOT 0x12 → LOAD_RDY 0x03`, `HOST_LOAD 0x08 → EP_RDY 0x0b`, and repeated `BLOCK_RDY 0x0a → BLOCK_DONE 0x09`. Four 1 MiB blocks and a 4,565-byte block covered the stock image file, then a zero-length terminal block. `BLOCK_END 0x0c → LOAD_DONE 0x04` finished transfer. The early `FW_START` timeout was later surpassed with ring and MSI setup, reaching `FW_START 0x05 → FW_CONFIG 0x0d` and `FW_RUN 0x06 → FW_RUNNING 0x0e`. Afterward the team validated RX, TX, Ethernet round trips, stock QCSAPI communication, association and internet access. The RX wrap repair belongs to the later stage of that progression.

Treat controller state, ring ownership and RPC as separate test outcomes. Preserve kernel ABI matching and require proven DMA quiescence before releasing memory. Useful remaining tests are longer traffic, reboot/reset behavior, teardown under load, IRQ loss and regulatory operation on a spare unit. Repeating initial BAR discovery and firmware transfer is useful when the first failing stage changes.

## Networking and current limits

The deployed project recorded WireGuard, dnsmasq-full nftsets, selective IPv4 routing, DNS filtering and a LuCI dashboard with traffic history. The ordinary WAN path stayed the default. DNS-based rules are approximate and do not promise ad-free playback. Several dashboard measurements remained incomplete, including scheduled VPN latency and VPN accounting attribution. This deployment work is independent of board or radio bring-up.

Before choosing a next step, identify your hardware revision, matching source baseline and the highest milestone that matters to your task. For a recovery project, resolve the electrical header and validated stock rollback. For board work, isolate the kernel change with a matching ABI. For Quantenna, begin at the runtime and teardown behavior recorded above and test earlier stages only if they regress.
