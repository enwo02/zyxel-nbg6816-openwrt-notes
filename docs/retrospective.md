# Historical retrospective · public reading copy

This is the earlier conversation-based retrospective, with household deployment details and unit-specific digests removed. Its status tables and proposals reflect what was known when it was written. Read the [section-by-section corrections](retrospective-review.md) before relying on any old claim or command. In particular, later original tags record 5 GHz client traffic and internet access, and the recovered source establishes the actual RAS checksum format, boot ABI and newer dashboard status. The [engineering chapters](index.md) are the maintained reference.

# 1. Executive summary

This document records the reverse engineering and experimental OpenWrt port of the **Zyxel NBG6816 (ARMOR Z1)**, conducted in December 2026. Its purpose is to preserve the technical knowledge required to maintain the port, recover the router, rebuild its firmware and continue work on the unusual Quantenna 5 GHz subsystem. It is written as a device-specific engineering reference rather than a general OpenWrt installation tutorial.

The project started with a second-hand router running an old vendor Linux 3.4 system. Instead of replacing the bootloader or discarding working hardware, the approach was to understand the existing boot chain, preserve the original flash, make a compatible firmware container, chainload a modern Linux kernel, bring up the device tree and use the built-in eMMC for persistent storage. The resulting router runs a custom OpenWrt 25.12.6 port with Linux 6.12.112. A separate experimental effort investigated the proprietary PCIe-connected Quantenna 5 GHz subsystem.

**The main result:** a modern OpenWrt system was demonstrated booting persistently from the internal eMMC, with wired networking, 2.4 GHz Wi-Fi, DNS ad blocking and selective WireGuard VPN routing. The original recovery mechanism was retained. The 5 GHz work progressed through PCIe enumeration, host/endpoint negotiation and firmware DMA transfer, with later boot/configuration experiments, but production-quality 5 GHz operation was not established in the recovered record.

## 1.1 Status at the end of the recovered record

| Subsystem | Status | Evidence / limitation |
|---|---|---|
| Stock flash backup | Verified in project | Eleven MTD dumps, 32 MiB total; original bootloader and calibration data preserved |
| WPS/TFTP recovery | Demonstrated | RRQ for `ras.bin`; diagnostic shim executed |
| Modern kernel boot | Demonstrated | OpenWrt initramfs, Linux 6.12.112 |
| SPI NOR | Demonstrated | 24 MHz fix; all eleven MTD devices detected |
| Ethernet / switch | Demonstrated | WAN and four LAN interfaces; DSA |
| eMMC | Demonstrated | 4 GB nominal device recognised after pinctrl change |
| Persistent root | Demonstrated | ext4 directly on `/dev/mmcblk0`; persistence across reboot |
| 2.4 GHz Wi-Fi | Demonstrated | Client connectivity and internet access; working on v0.2.0 |
| DNS ad blocking | Demonstrated | Normal Google resolution; `doubleclick.net` returned NXDOMAIN |
| WireGuard and PBR | Demonstrated | WireGuard tunnel handshake and actual YouTube policy counters |
| 5 GHz PCIe endpoint | Demonstrated | Quantenna PCI ID `1bb5:0008`; BAR2 BDA accessible |
| 5 GHz firmware transfer | Demonstrated | All five blocks and zero-length terminator acknowledged |
| 5 GHz boot/configuration | Experimental | Initial `FW_START` timeout; later progress towards configuration; final AP operation unverified |
| Dashboard / network isolation | Partial / planned | Monitoring and policy architecture discussed; full acceptance tests not recovered |
| Upstream OpenWrt support | Not established | Custom local port; no claim of upstream acceptance or official images |

## 1.2 Evidence conventions and scope

- **Observed:** a command output, hardware result or test explicitly recorded during the project.
- **Reported:** a conclusion or implementation detail recorded in the earlier project discussion; original source files are needed for independent verification.
- **Derived:** arithmetic or interpretation from recorded constants; not an additional hardware measurement.
- **Proposed:** an engineering recommendation, not a claim that it was implemented.
- **Unknown:** information not recovered, or conflicting historical descriptions that need the original source/logs to resolve.

This document is a retrospective reconstruction from project conversations, not a fresh read of the local source tree or a new hardware test. It intentionally distinguishes confirmed milestones from incomplete work. Exact flash-writing commands, proprietary header offsets, a complete boot shim listing, unabridged logs and the final Quantenna driver state must be recovered from the local repository before this can be considered a fully reproducible public installation guide. No firmware binaries or private credentials are included.

# 2. Hardware architecture

## 2.1 Device identification

| Item | Recovered value |
|---|---|
| Manufacturer / model | Zyxel NBG6816, ARMOR Z1 |
| SoC | Qualcomm IPQ8064 |
| CPU | Dual-core ARMv7, nominal 1.4 GHz |
| RAM | 512 MB nominal; `MemTotal` reported as 471312 KiB in one boot |
| NOR flash | 32 MiB SPI NOR |
| eMMC | 4 GB nominal; Linux reported approximately 3.69 GiB |
| Ethernet switch | Qualcomm Atheros QCA8337 |
| 2.4 GHz radio | Qualcomm/Atheros, driven by ath10k in this port |
| 5 GHz radio | Separate Quantenna Topaz-family subsystem over PCIe |
| Original Linux | 3.4.0, ARMv7, vendor-modified OpenWrt environment |
| New Linux | 6.12.112, OpenWrt 25.12.6 |
| OpenWrt board identifier | `zyxel,nbg6816` |
| OpenWrt target | `ipq806x` |

The exact PCB revision, SPI NOR chip manufacturer/model, Quantenna chip package marking, 2.4 GHz radio PCI ID, antenna chain configuration and UART header pinout were not recovered. Do not assume that another hardware revision is electrically or flash-layout compatible without inspecting it.

## 2.2 Logical block diagram

```text
                  +---------------------------+
                  | Qualcomm IPQ8064          |
                  | ARMv7 CPU / Linux host    |
                  +---------------------------+
                    |     |     |      |     |
             GSBI5 SPI  SDCC1   |      |     +-- 2.4 GHz radio
                    |     |     |      |         (ath10k)
                32 MiB   eMMC   |      |
                SPI NOR  4 GB   |      +-- PCIe0 -- Quantenna
                                |                   endpoint / 5 GHz
                           GMACs + QCA8337
                                |
                       WAN + LAN1 ... LAN4
```

This is a logical diagram reconstructed from the bring-up, not a verified PCB schematic. The Ethernet host-side links were inferred from the stock and modern network configuration; the precise 2.4 GHz physical attachment is not claimed by the diagram.

## 2.3 GPIOs and electrical access

| Signal | Recovered mapping | Confidence |
|---|---|---|
| WPS button | GPIO65 | Reported from stock analysis |
| RESET button | GPIO54 | Reported from stock analysis |
| eMMC SDCC1 pin group | GPIO38 through GPIO47 | Reported working pinctrl |
| Power LED | Used for repeating three-flash diagnostic | GPIO number not recovered |
| UART | Explored using external serial hardware | Header pinout, baud and electrical levels not recovered |

The project considered an ESP32 as a USB-to-UART bridge, keeping the Home Assistant Raspberry Pi independent. An Arduino was also available. For future work, identify GND and signal levels with a multimeter or oscilloscope; use a correctly levelled TTL adapter, cross TX/RX, and do not connect a power rail or an RS-232-level adapter to an unidentified header. Do not assume the voltage is 3.3 V simply because this is a router.

During UART experiments, the router temporarily stopped advertising its SSID. Power and both Wi-Fi LEDs appeared largely steady. A subsequent reset restored the original SSID/password, but the stock web interface complained about an invalid internet IP address. This was an observed troubleshooting episode, not evidence that UART itself caused permanent damage. Ethernet and TFTP were subsequently used for further work.

# 3. Stock system and flash preservation

## 3.1 Why the original flash matters

The router has both NOR and eMMC. NOR contains critical boot-chain components, per-device calibration and vendor firmware. A working OpenWrt root filesystem alone is not a complete recovery backup. Losing SBL, RPM, U-Boot, ART or per-device configuration can create a much more difficult recovery problem than losing an ordinary Linux installation.

The initial stock system was inspected over authenticated SSH. All eleven MTD regions were extracted and checked. The U-Boot region was 512 KiB. The original flash data should remain immutable in a private archive, with at least two independent copies.

## 3.2 NOR partition table

The sizes below were recorded from the original `/proc/mtd`. The offsets are **derived** by cumulatively adding the sizes under the assumption of the recorded contiguous order; they span exactly 32 MiB. Verify them against the actual DTS, `/sys/class/mtd` and original flash before any write.

| Device | Stock label | Offset | Size (hex) | Size |
|---|---|---:|---:|---:|
| mtd0 | SBL | `0x000000` | `0x100000` | 1 MiB |
| mtd1 | RPM | `0x100000` | `0x040000` | 256 KiB |
| mtd2 | u-boot | `0x140000` | `0x080000` | 512 KiB |
| mtd3 | env | `0x1c0000` | `0x010000` | 64 KiB |
| mtd4 | ART | `0x1d0000` | `0x010000` | 64 KiB |
| mtd5 | HLOS | `0x1e0000` | `0x200000` | 2 MiB |
| mtd6 | dualflag | `0x3e0000` | `0x010000` | 64 KiB |
| mtd7 | header | `0x3f0000` | `0x010000` | 64 KiB |
| mtd8 | romd | `0x400000` | `0x100000` | 1 MiB |
| mtd9 | rootfs_data | `0x500000` | `0x100000` | 1 MiB |
| mtd10 | rootfs | `0x600000` | `0x1a00000` | 26 MiB |
| End | Exclusive upper bound | `0x2000000` | — | 32 MiB |

The new DTS exposed corresponding partitions with stock-prefixed names, including `stock-sbl`, `stock-hlos`, and `stock-rootfs`. Preserve these labels and the actual source mapping when revising the DTS. The 2 MiB HLOS limit is a central reason the new kernel required a non-trivial boot solution.

Partition roles (some inferred from conventional names): SBL contains early boot components, RPM contains Qualcomm resource/power-management firmware, U-Boot contains the primary bootloader, env holds boot environment, ART holds radio calibration data, HLOS holds the original high-level operating system kernel, header/dualflag contain vendor update metadata, romd/rootfs_data contain vendor data/configuration, rootfs holds the stock filesystem. Exact contents and mutability of vendor-specific partitions must be checked, not inferred from names alone.

## 3.3 Original integrity values

Original hashes provided a comparison between the stock archive and later reads. Unit-specific digest values remain with the original archive. See the [release inventory](releases.md) for shareable image identities.

## 3.4 Repeatable read-only backup procedure (proposed reconstruction)

The following is a safe read-only workflow for an owner with working SSH access. It is not claimed to reproduce the exact original commands. Replace the IP with the actual current management address and verify that the host key belongs to the router. Save dumps on the workstation, not on a RAM-limited router. Do not overwrite the first good archive with later modified data.

```sh
ROUTER=root@YOUR_ROUTER_ADDRESS
mkdir -p stock-backup
chmod 700 stock-backup
ssh "$ROUTER" 'cat /proc/mtd' > stock-backup/proc-mtd.txt
ssh "$ROUTER" 'cat /proc/cmdline' > stock-backup/cmdline.txt
ssh "$ROUTER" 'dmesg' > stock-backup/dmesg.txt

# Only after confirming the device numbering from /proc/mtd:
for i in $(seq 0 10); do
    ssh "$ROUTER" "cat /dev/mtd$i" > "stock-backup/mtd$i.bin" \
        || exit 1
done

# macOS (Linux: sha256sum instead of shasum -a 256)
(cd stock-backup && shasum -a 256 mtd*.bin > SHA256SUMS)
wc -c stock-backup/mtd*.bin
```

Check each file length against `/proc/mtd`, not only the aggregate. If using a second read to verify consistency, ensure the stock firmware is not actively modifying its configuration. Record the firmware version, board revision and date privately. Inspect the environment and calibration dumps locally; never publish entire device-specific dumps as generic recovery images. A complete eMMC backup is a separate task from the NOR backup and should be taken from a quiescent or offline filesystem.

# 4. Reverse engineering the stock boot chain

## 4.1 Boot model

The working solution retained the original Qualcomm early boot components, U-Boot and vendor recovery path. A small compatible executable, referred to in the project as a boot shim, was used to load/relocate a modern kernel rather than expecting the old stock boot process to handle a large current OpenWrt image directly.

The approximate logical chain is:

```text
Power on
  -> Qualcomm early boot / SBL / RPM
  -> original U-Boot
      -> normal vendor boot / compatible installed image
      -> WPS recovery path: TFTP ras.bin
  -> stock-compatible shim in custom image
  -> load and relocate modern kernel payload
  -> Linux + DTB + command line
  -> initramfs (bring-up) OR eMMC ext4 (persistent root)
```

The exact sequence in which the stock loader invokes Zloader versus the installed shim, and the address at which every component resides during execution, require the original disassembly and assembly source. The above is a behavioural model, not a complete call graph.

## 4.2 Zloader and legacy uImage findings

The stock Zloader was extracted and inspected. Its command strings included:

```text
ATLD ATUR ATMB ATRF ATDU ATGO ATGU ATWF ATPIO
```

These are evidence of the vendor boot/maintenance command environment. Their exact semantics, argument syntax and effects were not fully recovered. Do not execute unknown commands on a working router, particularly those that may erase or program flash.

| Legacy uImage field | Zloader | Stock kernel |
|---|---|---|
| Load address | `0x5f000000` | `0x41508000` |
| Entry address | `0x5f0000bc` | `0x41508000` |
| Reported payload length | 10,454 bytes | 1,710,088 bytes |
| Reported CRC | Not recovered | `0x96a199a6` |

The Zloader entry lies `0xbc` bytes beyond its reported load address. The stock Linux load and entry addresses coincide. These are stock-image metadata, **not** automatically the correct relocation addresses for the modern OpenWrt image.

For independent inspection, standard legacy U-Boot uImage headers are 64 bytes long, use big-endian fields and have magic `0x27051956`. Their header CRC is computed with the header-CRC field zeroed; the data CRC covers the declared payload. These are standard uImage properties, distinct from any Zyxel-specific RAS checksum rules. `dumpimage -l` or `mkimage -l` from U-Boot tools can assist with inspection.

## 4.3 Zyxel RAS container

The original Zyxel update/recovery file is not an ordinary OpenWrt sysupgrade image. The project identified a 64 KiB vendor container header followed by rootfs and kernel regions. Two sets of geometry were recovered; they refer to different examined/reconstructed images and must not be merged into a single universal layout.

| Field | Examined Zyxel image | Reconstructed stock recovery |
|---|---:|---:|
| Model/version | NBG6816; exact version not recovered | V1.00(AAWB.0)C0 / NBG6816 |
| Header extent | `0x10000` | `0x10000` |
| Rootfs file offset | `0x10000` | `0x10000` |
| Rootfs region length | `0x1731000` | `0x1621800` |
| Kernel file offset | `0x1741000` | `0x1631800` |
| Kernel region length | `0x1a1000` | `0x1a2000` |
| Rootfs end = kernel start | Yes (derived) | Yes (derived) |

These are **file offsets within RAS**, not physical SPI NOR addresses. The order differs from the physical flash partition order: the RAS rootfs region precedes the RAS kernel region, while HLOS is earlier than rootfs in NOR.

The rootfs offset plus length reproduces the kernel offset in both cases. A region length can include padding and/or image wrappers, and is not necessarily the embedded uImage payload size. Exact Zyxel header fields, field endianness, model/version validation, checksums and any per-component integrity fields need to be extracted from the original builder and sample images. The project demonstrated that custom RAS files could be accepted, but this document does not invent the missing header specification.

## 4.4 Recovery-mode network parameters

A WPS-triggered TFTP recovery path was observed. The router acted as a TFTP client and sent a read request, so the workstation needed to serve the requested file, not upload it with a TFTP client.

| Parameter | Observed value |
|---|---|
| Trigger | WPS during recovery boot; exact hold/release timing not recovered |
| Router recovery IP | `192.168.1.1` |
| Workstation IP | `192.168.1.99` |
| Filename requested | `ras.bin` (case-sensitive) |
| Initial TFTP destination | UDP port 69 |
| Link | Direct wired Ethernet recommended; exact port used not recovered |

Recommended repeat procedure: disconnect WAN and other networks; use a wired workstation on an isolated network; assign the workstation `192.168.1.99/24`; serve the known-good `ras.bin` from a TFTP root; capture the traffic; trigger the already-verified recovery sequence; observe the RRQ and the complete transfer. A TFTP transfer can use additional UDP ports after the initial request. Do not interrupt power while the bootloader may be programming flash. A file transfer alone does not prove successful flash programming or kernel boot.

A useful non-invasive capture command (example, replace interface):

```sh
sudo tcpdump -ni en0 -vv 'arp or udp'
```

On macOS, verify that `en0` is actually the Ethernet adapter; on Linux use the appropriate interface. Serve only the required recovery file in an isolated TFTP root. The original server startup command and exact recovery timing were not recovered, so this section is intentionally not presented as a complete flash procedure.

# 5. Diagnostic payloads and kernel chainloading

## 5.1 Incremental strategy

Rather than trying to boot a full kernel immediately, the work established small, observable milestones:

1. Analyse original boot components, environment, firmware container and image metadata.
2. Build a compatible diagnostic image and feed it through stock WPS/TFTP recovery.
3. Demonstrate execution with an unmistakable LED pattern: three power-LED flashes repeated.
4. Introduce a chunked payload loader and validate the relocated kernel with a checksum/CRC diagnostic.
5. Start the modern kernel and look for a specific boot marker, then Ethernet ping and SSH.
6. Only after the RAM-based system worked, bring up persistent storage and install the ext4 root.

The three-flash diagnostic was a key result: it separated successful TFTP transfer and image acceptance from actual CPU execution of custom code. A later chunked diagnostic validated the relocated kernel before the full boot.

## 5.2 Recorded working chainloader characteristics

- A working shim was reported loading **3,498 chunks of 2 KiB**. If all chunks were full size, this corresponds to 7,163,904 bytes (about 6.83 MiB); the exact payload length and final-chunk handling need the assembly source.
- The new kernel boot included the marker `nbg6816_shim=1`.
- Modern OpenWrt successfully booted and became reachable at `192.168.1.1`.
- The stock U-Boot and ART remained intact according to subsequent comparisons.
- The modern kernel was too large to treat as a straightforward replacement within the 2 MiB stock HLOS partition.

The implementation used a custom shim and an image builder rather than rewriting U-Boot. The precise backing flash offset of the relocated kernel, relocation destination, entry address, register contract, cache/MMU state, memory overlap protections, DTB placement and error paths must be taken from the actual code. A wrong guess at any of these could produce a non-booting image.

## 5.3 Known file names

| File | Role |
|---|---|
| `bootshim-chainload-test.S` | Assembly chainload shim (reported file name) |
| `build-persistent-root-chainload.py` | Builder for persistent-root chainload image |
| `ras-openwrt-initramfs-test.bin` | Generated initramfs recovery/test image |
| `ras-openwrt-persistent-root-test.bin` | Generated persistent-root test image |
| `ras.bin` | Recovery filename requested by the stock loader; also archived release image |

Future changes should preserve the original compatibility path and test with initramfs first. Keep the exact successful build command, cross-toolchain version, linker script, map, disassembly, output size, complete checksum and boot logs alongside each build. The current documentation does not contain executable replacements for the missing original builder and shim.

# 6. OpenWrt device integration

## 6.1 Baseline build and source paths

The recovered successful system identified itself as:

```text
OpenWrt 25.12.6, r33311-981c978eff
Linux 6.12.112
Board: zyxel,nbg6816
```

The initial rootfs was initramfs and the modern system reported `br-lan`, `eth0`, `eth1`, `lan1` through `lan4` and `wan`. The kernel initially lacked functional NOR and eMMC access even though Ethernet was working. This confirmed that getting a kernel to boot and getting every board peripheral to work were distinct stages.

Reported OpenWrt integration paths:

```text
target/linux/ipq806x/files-6.12/arch/arm/boot/dts/qcom/
    qcom-ipq8064-nbg6816.dts
target/linux/ipq806x/image/generic.mk
target/linux/ipq806x/base-files/etc/board.d/02_network
```

The board DTS describes the hardware; `generic.mk` integrates the image/device definition; `02_network` configures initial network defaults. The full device definition, selected packages, patches, DTS includes and build environment need to be archived from the local tree.

## 6.2 Ethernet and DSA

Stock analysis and the modern device tree led to the following mapping:

| Function | Host interface / link |
|---|---|
| WAN | `eth0` / RGMII (reported mapping) |
| LAN | `eth1` / SGMII (reported mapping) |
| LAN user ports | `lan1`, `lan2`, `lan3`, `lan4` |
| WAN user port | `wan` |
| LAN bridge | `br-lan` |
| Switch | QCA8337, modern DSA driver |

The historical stock switch configuration reported VLAN 1 ports `1,2,3,4,6` and VLAN 2 ports `0,5`. The correspondence to physical external connectors and CPU-facing ports should be checked by the original DTS and link tests before publishing a wiring table. The new DSA representation differs from the stock `swconfig`-style model: configure user-facing `lan*` and `wan` ports and the bridge, rather than copying stock switch VLAN commands blindly.

Useful read-only diagnostics:

```sh
ip -br link
ip -br addr
bridge link
bridge vlan show
ubus call network.interface dump
uci show network
dmesg | grep -Ei 'qca8|dsa|gmac|sgmii|rgmii|mdio'
```

A public test should exercise every physical port independently, WAN DHCP, negotiated link speeds, bidirectional throughput, isolation between logical networks and operation across reboot. The recovered test confirms useful Ethernet operation, not every possible VLAN and offload combination.

## 6.3 SPI NOR bring-up: the 24 MHz fix

The original stock system exposed SPI flash via `spi5.0` / `m25p80`. The relevant IPQ8064 register blocks were reported as:

| Block | Address / value |
|---|---|
| GSBI5 | `0x1a200000` |
| SPI controller | `0x1a280000` |
| Failed initial SPI maximum | 25,000,000 Hz |
| Working SPI maximum | 24,000,000 Hz |

The first modern DTS configuration failed to probe the SPI NOR at 25 MHz. Reducing the requested maximum to 24 MHz resolved the observed issue and all eleven MTD partitions became visible. The GSBI5/QUP clocks were reported at 24 MHz. The exact root cause (clock generation, timing margin or another interaction) was not established by this single experiment.

Minimal reported DTS change, shown as a fragment within the existing flash node:

```dts
spi-max-frequency = <24000000>;
```

This is not a complete SPI node; it must be applied to the correct node in the original board DTS. Verify the chip-select, pinctrl, compatible string, MTD offsets and clock parents against the original working revision. Do not change frequency and layout simultaneously when debugging.

Acceptance checks:

```sh
cat /proc/mtd
dmesg | grep -Ei 'spi|nor|mtd|qup'
ls /sys/class/mtd
```

Check that eleven partitions match the stock sizes and that read-only digests of protected data still match their backups. A successful probe does not on its own prove reliable writes.

## 6.4 eMMC bring-up: the SDCC1 pinctrl fix

The initial initramfs boot had no `/dev/mmcblk0`. Stock information and pin mapping indicated SDCC1 as the eMMC controller. The solution was to enable the controller and explicitly configure the eMMC pins. The recorded maximum clock was 48 MHz and the bus width was eight bits.

| Pins | Function | Drive strength | Bias |
|---|---|---:|---|
| GPIO38, 39, 40, 41, 43, 44, 45, 46, 47 | `sdc1` | 10 mA | Pull-up |
| GPIO42 | `sdc1` | 16 mA | Pull-down |

GPIO42 was handled separately, consistent with a clock-line treatment; the exact signal assignment per pin should be verified from the DTS/SoC documentation rather than assumed. The following is a reconstruction of the reported pinctrl values, not a verbatim copy of the working DTS:

```dts
/* Inside the appropriate existing IPQ8064 pinctrl node. */
emmc_pins: emmc-pins {
    data-cmd-pins {
        pins = "gpio38", "gpio39", "gpio40", "gpio41",
               "gpio43", "gpio44", "gpio45", "gpio46", "gpio47";
        function = "sdc1";
        drive-strength = <10>;
        bias-pull-up;
    };
    clk-pin {
        pins = "gpio42";
        function = "sdc1";
        drive-strength = <16>;
        bias-pull-down;
    };
};

/* Controller fragment, merge with original working node. */
&sdcc1 {
    status = "okay";
    bus-width = <8>;
    max-frequency = <48000000>;
    pinctrl-names = "default";
    pinctrl-0 = <&emmc_pins>;
};
```

After the fix, the kernel recognised a high-speed MMC device, identifier `004G90`. The following hardware details were recorded:

| Property | Observed value |
|---|---|
| Host | `mmc0` |
| Device | `/dev/mmcblk0` |
| Product identifier | `004G90` |
| CID | Recorded privately for the tested unit; omitted here |
| User area | Approximately 3.69 GiB |
| Boot hardware partitions | `mmcblk0boot0`, `mmcblk0boot1`, 2 MiB each |

The CID is a per-device hardware identifier. It is omitted here; the values in this retrospective are otherwise generally device-family-specific. The boot hardware partitions were discovered, but no need to program them was established.

Useful checks:

```sh
dmesg | grep -Ei 'mmc|sdcc'
ls -l /dev/mmcblk*
cat /proc/partitions
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
```

`lsblk` may need an additional package on a minimal OpenWrt image. Keep eMMC boot partitions and the user area distinct. Do not alter hardware boot partition access flags or eMMC configuration registers as part of ordinary rootfs installation.

# 7. Persistent root filesystem

## 7.1 Design and result

The modern persistent system uses the eMMC user area directly as an ext4 filesystem rather than a conventional partition such as `/dev/mmcblk0p1`. The boot command line was recorded as:

```text
root=/dev/mmcblk0 rootfstype=ext4
```

The chainloader/modern kernel lives in the custom NOR boot arrangement; the writable Linux root is on eMMC. This is a useful separation: the stock boot components and compatible recovery path are retained, while the root filesystem is much larger than the SPI NOR budget. Approximately 3.4 GiB was reported available on the mounted system. A file written before reboot remained present afterwards, verifying actual persistent operation rather than merely RAM-based initramfs.

Packages discussed for the persistent-storage build included `kmod-fs-ext4`, `block-mount`, `e2fsprogs`, `parted` and `luci`. Verify the real release manifest before relying on the presence of these tools. The kernel must be able to access its root filesystem early; SDCC1/MMC and ext4 support must be available at the required boot stage, not merely installed on the rootfs after the fact.

## 7.2 Installation sequence (design-level, not a flash recipe)

1. Verify and back up the stock NOR and eMMC; retain a tested recovery image.
2. Boot the proven initramfs RAS build and establish SSH over a wired isolated link.
3. Verify device identity, MTD mapping and eMMC presence. Determine whether the eMMC contains any data that must be preserved.
4. Use the actual project builder and documented rootfs-install procedure to prepare the ext4 rootfs in the **user area** of the eMMC. Do not write the eMMC boot hardware partitions.
5. Use the matching persistent-root RAS image and kernel ABI. Confirm that the command line points to the direct ext4 device.
6. Reboot, inspect `mount` and `/proc/cmdline`, and perform a persistence test. Test Ethernet before restoring wireless and advanced networking.

The actual formatting/image-writing command was not recovered; guessing one would risk destroying the wrong data. A whole-device ext4 image and a tar archive require different installation methods. Examine the original rootfs artifact and local instructions before writing it. Do not run a generic `sysupgrade` on this custom boot arrangement unless the port explicitly implements and tests that upgrade path.

Read-only verification and a small persistence test:

```sh
cat /proc/cmdline
cat /proc/mounts
df -h
cat /proc/mtd
uname -r
printf '%s\n' 'NBG6816 persistence test' > /root/persistence-test.txt
sync
# Reboot only when it is safe to interrupt the router.
# After reboot:
cat /root/persistence-test.txt
```

## 7.3 Upgrade implications

A persistent `/etc` is convenient but can also preserve outdated configuration across a kernel upgrade. An updated rootfs must contain modules matching the exact kernel ABI, radio firmware and required networking packages. Preserve a compatible kernel/rootfs pair, backup configuration separately and retain a working initramfs rescue image. Treat the NOR boot arrangement and the eMMC root as related but separately recoverable components.

# 8. Working 2.4 GHz wireless

The 2.4 GHz subsystem used ath10k in the new OpenWrt port. A client could connect and access the internet. One early speed test was described as '10 megabytes down and 10 megabytes up'; the original test unit and screenshot were not recovered, so this is not a validated 80 Mbit/s or 10 Mbit/s benchmark.

The v0.2.0 bring-up explicitly restored ath10k `board.bin` and `firmware-2.bin` and confirmed that 2.4 GHz Wi-Fi worked. The exact firmware directory, radio chip ID, board calibration handoff and package list should be captured from the local files. Do not assume that a generic board file is equivalent to the correct calibration data for this hardware.

Useful diagnostics:

```sh
dmesg | grep -Ei 'ath10k|firmware|calibration|board'
uci show wireless
iw dev
iw dev
iw phy
```

Test at the correct regulatory domain, with permitted channels and transmit power. Test association, DHCP, DNS, throughput and sustained traffic after a reboot. Keep a wired fallback while changing radio settings. Failure of the 5 GHz subsystem is independent of whether ath10k successfully brings up 2.4 GHz.

# 9. Quantenna 5 GHz: architecture and reverse engineering

## 9.1 Why the 5 GHz radio is different

The 5 GHz radio is not another ordinary ath10k device. The Quantenna subsystem is a separate PCIe endpoint with its own firmware and control plane. The IPQ8064 host must negotiate a boot protocol, load endpoint firmware, establish a data path and communicate with the endpoint's management software. A successful PCIe probe or a working firmware transfer does not imply that a Linux Wi-Fi interface is available.

The investigation therefore treated the 5 GHz subsystem as an independent embedded system. The goal was to preserve the working 2.4 GHz router while testing each Quantenna stage separately. This is particularly important because experimental DMA code runs with kernel privileges and can corrupt host memory if addresses, lengths, ownership or ordering are wrong.

```text
IPQ8064 / Linux host                     Quantenna endpoint
+--------------------------------+       +----------------------+
| qdpc-host / diagnostic driver  | PCIe  | Boot protocol / BDA  |
| PCI BAR access                 |<----->| Endpoint bootloader  |
| DMA mapping / firmware chunks  |------>| Firmware RAM         |
| RX/TX descriptor rings         |<----->| Virtual Ethernet     |
| qtn0 / QCSAPI control          |<----->| Radio management     |
+--------------------------------+       +----------+-----------+
                                                    |
                                             5 GHz MAC / PHY
```

The diagram is a working architectural model; the exact firmware-side implementation remains proprietary. The virtual Ethernet/control link and radio AP are separate validation targets.

## 9.2 Extracted stock software

The original root filesystem was extracted on the Ubuntu build machine under `~/router-project/stock-rootfs`. It contained the endpoint firmware, a Linux 3.4 host kernel module and user-space QCSAPI tools.

| File | Recovered size / description |
|---|---|
| `topaz-linux.lzma.img` | 4,198,869 bytes; 2015-era firmware, legacy uImage metadata |
| `qdpc-host.ko` | Approximately 31 KB; original Linux 3.4 driver |
| `libqcsapi_client.so.1.0.1` | 301,595 bytes |
| `qcsapi_sockrpc_static` | 456,101 bytes |
| `qcsapi_sockrpc` | 210,137 bytes |

The original module was reported at `/lib/modules/3.4.0/qdpc-host.ko`. The endpoint firmware's uImage load and entry addresses were both `0x8472a000`. These refer to the **endpoint's** address space, not the host kernel's address space or a DMA bus address.

Despite the `static` name, the recovered QCSAPI tools were reported as dynamically linked against uClibc. A modern OpenWrt userland therefore cannot be assumed to execute them directly. Inspect their ELF headers and interpreter with `file` and `readelf -l -d` and identify the exact runtime requirements. Options include rebuilding an available compatible client or using a carefully isolated compatible user-space runtime. Do not copy old incompatible kernel modules into the modern `/lib/modules` directory.

Stock binaries should be kept private unless their redistribution terms explicitly allow publication. Publish extraction instructions and checksums instead of assuming firmware can be redistributed.

## 9.3 Host-driver port

A source repository named `qdpc-host` under GitHub user `zhangjingye03` was cloned as the basis for a modern driver port. The recorded port had:

| Item | Recovered value |
|---|---|
| Repository reference | `zhangjingye03/qdpc-host` |
| Port branch | `linux-6.12-port` |
| Tag | `v0.1.0-build` |
| Commit prefix | `ac4977b` |
| Build target | ARMv7, Linux 6.12.112 |
| Module size | Approximately 161 KiB |
| Reported vermagic | `6.12.112 SMP mod_unload ARMv7 p2` |

The build success was a milestone, not proof of runtime correctness. Kernel module ABI checks also include configuration and, where enabled, symbol version information. A module built for a different OpenWrt ABI can fail to load even with the same Linux version string.

The original source review identified issues that need explicit attention in a modern kernel port:

| Area | Finding / required engineering work |
|---|---|
| PCI probe | Handle failures from PCI enablement, BAR reservation and mapping; unwind on partial failure |
| Firmware loading | Replace unbounded status polling with timeouts; validate every image and block length |
| DMA address handling | Remove unsafe `virt_to_bus()` assumptions; use the Linux DMA API and verify the endpoint translation |
| DMA lifetime | Allocate/map before giving ownership to hardware; unmap/free only after completion or proven quiescence |
| RX/TX data path | Validate lengths, descriptors, ring indices and ownership; handle buffer refill and backpressure |
| Ordering | Use appropriate MMIO accessors and DMA barriers at descriptor and doorbell transitions |
| Error handling | Disable DMA/interrupts safely; stop endpoint access before freeing rings |
| Netlink / QCSAPI | Validate message lengths, bounds, interface state and privilege assumptions |
| Removal / reset | Ensure asynchronous callbacks, interrupts, work queues and DMA are stopped before teardown |

This table combines the recovered code-review findings with proposed engineering remedies. It does not imply that all defects were fixed in the port.

## 9.4 Experimental OpenWrt branch

The Quantenna work was isolated in `experimental/quantenna-5ghz`, branching from the known-good OpenWrt baseline at commit `32d31143299ca95e655fce35bff586b8c40209cb` (prefix `32d3114`). PCIe0 was enabled in the board DTS:

```dts
/* Use the actual PCIe controller label from the working DTS. */
&pcie0 {
    status = "okay";
};
```

This is a minimal reported change, not a full DTS patch. Any required regulator, reset GPIO, clock, PHY or interrupt definitions must come from the original source. Do not switch the production router to an experimental branch without a known-good recovery route.

# 10. PCIe discovery and Board Data Area (BDA)

## 10.1 Enumeration and resources

The Quantenna endpoint appeared in Linux at PCI address `0000:01:00.0` with vendor/device ID `1bb5:0008`.

| Resource | Recorded value |
|---|---|
| PCI address | `0000:01:00.0` |
| Vendor/device ID | `1bb5:0008` |
| BAR0 physical window | `0x08000000–0x0800ffff` (64 KiB) |
| BAR2 physical window | `0x08020000–0x0802ffff` (64 KiB) |
| BDA location | BAR2 |
| PCI command during non-DMA negotiation | `0x0142`; bus mastering off |

BAR addresses are assigned host PCI resources and should not be hard-coded across boots or hardware. In a driver use `pci_resource_start()`, `pci_resource_len()` and managed or correctly paired mapping calls. The offsets inside the device-defined BDA are a separate concept from the dynamically assigned BAR base.

Read-only discovery commands (the `pciutils` package may be necessary):

```sh
lspci -nn
lspci -vv -s 01:00.0
cat /sys/bus/pci/devices/0000:01:00.0/resource
cat /sys/bus/pci/devices/0000:01:00.0/vendor
cat /sys/bus/pci/devices/0000:01:00.0/device
```

## 10.2 Recovered BDA register map

The following offsets are relative to BAR2, not absolute addresses. Field descriptions are recovered interpretations from the driver/diagnostics; access widths, endian convention, read/write permissions and handshake ordering must be checked against the actual source before issuing writes.

| Offset | Field / interpretation | Recorded observation |
|---:|---|---|
| `0x04` | Firmware / boot state | `0x07`, `0x11`, `0x04` seen or identified |
| `0x08` | DMA address mask | `0xbfffffff` |
| `0x0c` | DMA translation offset | `0xbe000000` |
| `0x10` | Flags | `0x00010000` during negotiation |
| `0x14` | Firmware image address field | Exact final write values need loader log |
| `0x18` | Firmware image size field | Block length / transfer metadata, source check needed |
| `0x98` | RX ring base | Interpretation recovered from source review |
| `0x9c` | RX ring count | Interpretation recovered from source review |
| `0xa0` | TX ring base | Interpretation recovered from source review |
| `0xa4` | TX ring count | Interpretation recovered from source review |
| `0xac` | Shared index | Exact ownership and format not recovered |

An earlier diagnostic dump explicitly showed zeros at `0x074`, `0x078`, `0x07c` and `0x080` at that particular stage. These zero values do not establish that the fields are unused. The full BDA dump, initial/reset values, reserved bytes and all firmware state codes are outstanding documentation items.

## 10.3 Firmware state codes and phases

| Name | Code | Meaning / evidence |
|---|---:|---|
| `FW_HOST_RDY` | `0x07` | Host ready stage |
| `FW_TARGET_RDY` | `0x11` | Endpoint ready; observed after negotiation |
| `LOAD_DONE` | `0x04` | Firmware loading completion stage reported |
| `FW_START` | Not recovered | An early start attempt timed out |
| `FW_CONFIG` | Not recovered | Later experiments reported reaching configuration |
| `FW_RUN` | Not recovered | Not sent in one recorded later diagnostic |

Do not assume these form a monotonically increasing numeric sequence. The logical order and exact host/endpoint ownership of each state transition must be recovered from the original module and the diagnostic source. It is also important to distinguish the endpoint bootloader state from a QCSAPI RPC result: an early discussion described a successful negotiation as QCSAPI-related, but the BDA state `0x11` and the zero handshake result alone do not prove that a user-space QCSAPI RPC completed.

# 11. Firmware loading experiments

## 11.1 Stage 1: no-DMA negotiation

A staged diagnostic module named `qdpc_diag_negotiate.ko` was loaded from `/tmp` on the running router:

```sh
# Historical command; requires the matching experimental module.
insmod /tmp/qdpc_diag_negotiate.ko
dmesg | tail -15
```

Recorded outcome:

```text
PCI endpoint:       0000:01:00.0
Handshake result:   0
Target state:       0x11 (FW_TARGET_RDY)
DMA offset:         0xbe000000
DMA mask:           0xbfffffff
Flags:              0x00010000
PCI command:        0x0142
Bus mastering:      disabled
```

The key result was that the endpoint understood the host negotiation without enabling DMA. This isolated BAR mapping, initial handshake and shared-register access from potentially hazardous data transfers. The exact initial state writes and timeouts should be copied from the diagnostic module's source.

## 11.2 Stage 2: address translation dry run

A dry-run firmware-loader test allocated/mapped memory and calculated the endpoint-visible DMA address without triggering a transfer.

| Quantity | Recorded value |
|---|---:|
| Firmware byte length | 4,198,869 |
| Example host physical/DMA address | `0x47800000` |
| Negotiated offset | `0xbe000000` |
| Negotiated mask | `0xbfffffff` |
| Calculated endpoint address | `0x05800000` |

One arithmetic expression consistent with this single example, using 32-bit unsigned arithmetic, is `(0x47800000 + 0xbe000000) & 0xbfffffff = 0x05800000`. The mask and offset ordering may not be uniquely determined from this one example; the exact driver translation must be checked against its source and multiple test vectors. Treat `0x47800000` as an example observed address, not a constant that can be reused for future allocations. A `dma_addr_t` is not in general a CPU physical or virtual address.

This stage passed validation without initiating DMA. It was a good separation of arithmetic/address validation from actual hardware activity.

## 11.3 Stage 3: real firmware DMA transfer

The next diagnostic enabled PCI bus mastering and transferred the firmware in bounded blocks. The recovered log describes five non-empty blocks and a zero-length termination marker:

| Block | File start (derived) | Length |
|---:|---:|---:|
| 1 | `0x000000` | 1,048,576 B (1 MiB) |
| 2 | `0x100000` | 1,048,576 B |
| 3 | `0x200000` | 1,048,576 B |
| 4 | `0x300000` | 1,048,576 B |
| 5 | `0x400000` | 4,565 B |
| End marker | After file end | 0 B |
| Total | | 4,198,869 B |

All five blocks and the zero marker were acknowledged. The total is four full 1 MiB blocks plus the final 4,565 bytes; a shorthand in an earlier summary incorrectly implied five full MiB blocks. The actual byte count is internally consistent. This was the major firmware transfer milestone: PCIe transport, DMA negotiation and the endpoint loader were demonstrably functional at least for this image.

The exact block-level state transitions, timeout durations, doorbell mechanism, reuse of DMA buffers and acknowledgement values need the full original logs. The safest reconstruction is the actual tested diagnostic rather than a new loader based solely on the BDA table.

## 11.4 Stage 4: starting the endpoint and QCSAPI

An early attempt reported that transfer completed but the subsequent `FW_START` wait timed out. Later work reported successful negotiation/transfer/boot and experiments reaching `FW_CONFIG`, with `FW_RUN` not sent in one recorded diagnostic. A `qtn0` virtual/control interface and QCSAPI communication were investigated. The surviving record does not contain the complete later boot trace or exact successful QCSAPI calls and responses; it is therefore not possible to establish the final endpoint state or claim a working 5 GHz access point.

These historical observations are not necessarily contradictory: different diagnostic modules, reset states and experiments can reach different points. Keep them as individual milestones until the full logs and code identify exactly what changed between runs.

The next investigation should determine which transition the endpoint is waiting for, which configuration structures it expects and whether ring setup is a prerequisite. Compare the original driver's order of PCI setup, DMA mapping, firmware transfer, endpoint start, ring initialisation, configuration, run and control-plane startup. Do not issue arbitrary state values just to see whether the endpoint responds.

## 11.5 Proposed target validation ladder

| Stage | Acceptance test |
|---|---|
| 0. Baseline | Known-good 2.4 GHz/Ethernet/eMMC image remains recoverable |
| 1. PCIe | Endpoint enumerates with correct ID; resources mapped safely |
| 2. Read-only BDA | Stable, understood initial register snapshot |
| 3. Negotiation | Endpoint reaches expected ready state; bus mastering remains off |
| 4. DMA dry run | Bounds, mapping and translation validated; no transfer |
| 5. Firmware transfer | Every block acknowledged, correct total and termination |
| 6. Endpoint start | Verified start transition and stable firmware-ready indication |
| 7. Ring setup | RX/TX ring addresses, counts, indices and ownership verified |
| 8. Configuration/run | Correct vendor configuration sequence and expected final state |
| 9. Virtual Ethernet | Stable `qtn0` data/control traffic without DMA or kernel errors |
| 10. QCSAPI | Real RPC request and valid response, including status/error codes |
| 11. Radio AP | SSID visible, regulatory settings valid, client authenticates |
| 12. Data path | DHCP, DNS, bidirectional throughput and bridge isolation |
| 13. Reliability | Reboot, unload/reload or supported reset, long-duration and error-path tests |

For each stage, save the exact module hash, source commit, kernel ABI, firmware hash, register dump before and after, elapsed times and failure reason. The boot-time firmware protocol should eventually be represented as an explicit state machine with well-defined timeouts and recovery, rather than a series of unbounded polling loops.

# 12. Release history and reproducibility

## 12.1 v0.1.0 — known-good baseline

A stable baseline was archived before the experimental 5 GHz effort. The record identifies:

| Item | Value |
|---|---|
| Release | `v0.1.0` |
| OpenWrt source commit | `32d31143299ca95e655fce35bff586b8c40209cb` |
| Release directory | `~/router-project/releases/v0.1.0/` (reported local path; another record describes a Mac archive) |
| Recovery file | `ras.bin` |
| RAS SHA-256 | `1d3a21af13b3bb6bff9d029046275779719ecdf33553ea9e84f0b0fef3a33133` |
| Archived items | RAS, kernel, `.config`, `/etc` backup, package inventory |
| Package count | 175 (reported) |
| Private configuration archive | Readable by owner, mode `0600` |

This was the stable 2.4 GHz/OpenWrt reference. Keep the image immutable and do not replace it with a 5 GHz experiment under the same name. Recompute the SHA-256 before use and compare against the recorded value. The full source tree and release manifest were not available for direct inspection when writing this document.

## 12.2 v0.2.0 — persistent network feature build

On 14 December 2026 a new build generated initramfs, persistent RAS and rootfs artifacts. The build log reported: `All RAS and uImage CRC checks passed. Hardware boot not verified.` That was an appropriate build-time distinction; later same-day testing did verify the persistent eMMC boot.

| Artifact | Recovered SHA-256 prefix / suffix |
|---|---|
| Initramfs RAS | `0dc01b31…77e` |
| Persistent RAS | `3dc6956b…e4b6` |
| Rootfs | `783ec57b…944f` |

These are incomplete historical hash strings and cannot be used for actual checksum verification. Recompute full SHA-256 values from the files. Do not infer any missing digits.

Later hardware output confirmed v0.2.0 persistent eMMC boot, a kernel ABI identifier beginning `1df14b72…`, loaded WireGuard support, dnsmasq-full 2.93, restored ath10k board/firmware files and working 2.4 GHz Wi-Fi. The later DNS and PBR tests in Section 13 further validate the network feature build. The record does not prove that all experimental Quantenna code was integrated into this version or that 5 GHz was operational.

## 12.3 Suggested project repository structure

The following layout is a **proposal** for consolidating the actual existing repositories and artifacts. It is not a claim that all these directories already exist.

```text
router-project/
  README.md
  docs/
    NBG6816-porting-notes.md
    flash-layout.md
    ras-format.md
    boot-chain.md
    quantenna-protocol.md
    recovery.md
    test-matrix.md
  openwrt/                      # pinned source or submodule
  patches/                      # reviewable device support delta
  bootshim/
    bootshim-chainload-test.S
    linker-script-and-build-files
  tools/
    build-persistent-root-chainload.py
    image-validation-tools
  quantenna/                    # source, not proprietary firmware
    qdpc-host/                  # pinned source or submodule
    diagnostics/
  configs/
    openwrt.config
    network.example
    firewall.example
  releases/
    v0.1.0/
    v0.2.0/
  logs/                         # sanitised, dated test evidence
  private/                      # excluded from version control
    stock-backup/
    stock-rootfs/
    router-config-backup/
```

Each release should contain a manifest with source commits, patch hashes, toolchain and compiler versions, target, exact kernel ABI, firmware version/hash, build commands, complete SHA-256 sums, artifact sizes, test status, known limitations and recovery procedure. Pin the upstream source rather than relying on an unqualified current branch. The actual local checkout paths should be recorded separately if a Mac and Ubuntu VM both hold parts of the project.

## 12.4 Read-only collection commands for the development workstation

Once the local terminal is available, collect the actual source and history before further modifications. These are proposed inspection commands; execute from the relevant repository and avoid publishing sensitive files.

```sh
cd ~/router-project
find . -maxdepth 3 -type f \
  \( -name '*.S' -o -name '*.py' -o -name '*.dts' \
     -o -name '*.patch' -o -name '*.log' -o -name 'SHA256SUMS' \) \
  -print

# Run inside each relevant Git checkout:
git status --short
git log -20 --oneline --decorate
git branch -avv
git tag -n
git rev-parse HEAD
git diff --stat
```

Capture the actual changes relative to the pinned upstream revision, including uncommitted work and untracked source. Git history alone will miss files that were never committed. Do not dump private keys, full `/etc` contents, shell history or VPN configuration to a public issue or repository. On 14 December the project moved towards a Codex/local terminal workflow using SSH key authentication; this is useful for gathering the missing artifacts but is not evidence that the source has already been archived publicly.

# 13. Router functionality beyond the port

## 13.1 Network architecture and goals

The intended deployment was a router providing Wi-Fi and networking services without an external network-services host. The upstream router provides internet via Ethernet. The OpenWrt router handles its own LAN and network services, with the goal of a private network and a separately isolated guest network. DNS ad blocking and selected VPN routing should benefit both networks without requiring an additional server.

```text
Upstream internet router
          |
         WAN
          |
    ARMOR Z1 / OpenWrt
          |
          +-- ordinary WAN route (default)
          +-- WireGuard VPN (selected domains / policy)
          +-- DNS filtering
          +-- private LAN / Wi-Fi
          +-- isolated shared LAN / Wi-Fi (intended)
```

Use the management address and hostname configured for your own unit. Private deployment addresses, credentials and device details have been omitted.

## 13.2 DNS ad blocking

The v0.2.0 network build used dnsmasq-full 2.93 and DNS ad blocking. A functional test showed ordinary Google DNS resolution still worked while `doubleclick.net` returned NXDOMAIN. This proves the tested domain was blocked without breaking the tested ordinary domain; it does not establish coverage against every ad network or every client.

Suggested repeat verification, from a client using the router's DNS:

```sh
nslookup google.com YOUR_ROUTER_ADDRESS
nslookup doubleclick.net YOUR_ROUTER_ADDRESS
```

Confirm both intended networks use the filtering resolver, including DHCP-advertised DNS and IPv6 configuration. Clients using encrypted DNS or hard-coded resolvers may bypass DNS-level filtering. Avoid breaking required services by indiscriminately blocking all HTTPS traffic to DNS providers.

The project preference was to keep ad blocking native to OpenWrt rather than use Pi-hole on the Raspberry Pi. The exact adblock package, blocklist URLs, schedule and UCI settings need the release manifest/configuration, rather than guesses based on usual OpenWrt packages.

## 13.3 Selective WireGuard VPN routing

The tested design used a WireGuard endpoint, with the default route remaining via the ISP router. Policy-based routing (PBR) and `dnsmasq.nftset` were used for YouTube-related domains and both LAN subnets. This avoided forcing all traffic through the VPN.

Observed late-14-December validation:

| Metric | Recorded value |
|---|---:|
| WireGuard handshake | Active |
| Default internet route | ordinary ISP route |
| YouTube PBR counters | 1,849 packets / 909 kB |
| WireGuard received | 25.7 MB |
| WireGuard sent | 1.02 MB |

These are point-in-time counters, not a speed benchmark. The project described this configuration as an ad-free YouTube routing setup; the counters independently establish traffic through the policy and tunnel, not a guaranteed ad-free experience for all accounts, devices or future service changes.

Useful inspection commands (depending on installed PBR version):

```sh
wg show
ip rule show
ip route show table all
nft list ruleset
/etc/init.d/pbr status
logread | grep -Ei 'pbr|dnsmasq|wireguard'
```

Do not publish `wg showconf` output or raw `/etc/config/network` without redaction: it can contain WireGuard private keys. Save the actual PBR configuration as a sanitised example, including domain lists, source networks, nftset configuration, firewall/zone bindings and the chosen failure policy. Decide explicitly whether the selected traffic should fail closed when VPN is down or fall back to WAN. Test IPv6 separately; a working IPv4 tunnel does not establish that IPv6 follows the same policy.

## 13.4 Network dashboard and performance monitoring

The monitoring plan included `nlbwmon` and `luci-app-nlbwmon`, with persistent network statistics stored on eMMC. The exact final storage path and dashboard implementation were not recovered. A read-only dashboard was preferred initially, with standard LuCI retained as a fallback and later VPN/DNS controls through OpenWrt's normal management interfaces (`ubus`, `rpcd`, UCI).

A late terminal transcript shows the following commands entered:

```sh
sysctl -w net.core.rmem_max=524288
mkdir -p /etc/sysctl.d
```

The runtime command returned `net.core.rmem_max = 524288`. A subsequent command to write a sysctl file was visible only in truncated form. The final file name, content, reason for the tuning and persistence across reboot are not established. Do not treat it as a mandatory driver setting. Verify with `sysctl net.core.rmem_max` and inspect the actual `/etc/sysctl.d` files.

## 13.5 Instagram investigation (separate from the hardware port)

Router-level DNS filtering was judged insufficient for many Instagram advertisements because ads can be embedded in the same encrypted API responses or served from infrastructure shared with normal content. Browser-level cosmetic/content filtering has more context than DNS; broad IP or domain blocking would risk breaking Instagram itself. A region-based VPN experiment was discussed, but no reliable ad-free result or working endpoint for this purpose was established in the recovered project record. HTTPS interception was considered impractical for this router and would introduce substantial privacy, certificate and application-compatibility problems.

Keep this separate from the proven YouTube VPN routing and the underlying OpenWrt port. It is an optional networking experiment, not a requirement for the firmware to work.

# 14. Troubleshooting and recovery reference

## 14.1 Identify the failing layer before modifying anything

| Symptom | First investigation | What it does not prove |
|---|---|---|
| No SSID, LEDs on | Check Ethernet, DHCP, SSH, boot log and radio status | Not necessarily a bricked bootloader |
| TFTP RRQ visible | Verify server, filename, IP and packet transfer | Not proof of successful installation |
| Three-flash diagnostic | Custom code executed | Not proof of modern Linux boot |
| Ping/SSH on initramfs | Linux and basic Ethernet alive | Not proof of persistent storage |
| No `/proc/mtd` entries | SPI controller, clock, pinctrl, flash probe | Not necessarily damaged NOR |
| No `mmcblk0` | SDCC1 enablement, pinctrl, voltage/clock | Not proof of damaged eMMC |
| Root mount failure | Kernel cmdline, ext4, MMC availability, image compatibility | Not automatically a bootloader fault |
| Module refuses load | Kernel ABI, vermagic, dependencies and symbol versions | Not necessarily bad hardware |
| Quantenna PCIe missing | PCIe controller, endpoint reset/power, enumeration | Cannot debug QCSAPI yet |
| Firmware transfer works, start times out | State transitions, config prerequisites, logs | Not proof of working 5 GHz |
| VPN active, policy not matching | DNS sets, nft rules, source network, IPv6, counters | Handshake does not establish traffic routing |
| DNS adblock misses app ads | Shared domains, encrypted DNS, embedded responses | Not necessarily broken DNS filtering |

## 14.2 Read-only health snapshot for future debugging

The following proposed commands collect useful information without flashing anything. Some tools may not be installed. Outputs can contain MAC addresses, private addresses, hostnames and device details; keep them private or sanitise before posting.

```sh
ubus call system board
uname -a
cat /proc/cmdline
cat /proc/mtd
cat /proc/partitions
cat /proc/meminfo | head
mount
df -h
ip -br link
ip -br addr
ip route show
bridge vlan show
iw dev
logread | tail -100
dmesg | tail -150
```

For an unstable PCIe experiment, capture the logs on the workstation over SSH rather than relying only on `/tmp` or the router's ring buffer. A hard crash may erase the most important evidence. A correctly wired serial console can be valuable at that stage once its pinout and settings are independently established.

## 14.3 Recovery principles

Keep at least three separately identified artifacts: the original stock backups/recovery image, the known-good OpenWrt initramfs RAS and the matching persistent OpenWrt image/rootfs pair. Recovery must not depend on the 5 GHz radio, VPN tunnel, Wi-Fi credentials or a working eMMC root. A directly connected wired workstation and the stock recovery path are the preferred fallback while they remain functional.

Never assume `ras.bin` means the same image in every directory. Identify it by full hash and release label before placing it in the TFTP root. Do not restore another unit's ART, bootloader environment or full NOR dump indiscriminately. Avoid raw writes to `mtd0`–`mtd4` as part of routine upgrades. If the recovery path stops functioning, identify the actual boot failure and obtain a verified board-specific recovery procedure before attempting more invasive writes or external programming.

# 15. Chronology of recovered milestones

Dates are approximate local project days; several experiments crossed midnight and some prior logs were retrieved as summaries rather than full transcripts.

| Date | Milestone |
|---|---|
| 10 Dec | Identify ARMOR Z1; define modern OpenWrt, filtering, selective VPN and dashboard goals; plan serial access |
| 11–12 Dec | UART/network troubleshooting; reset; investigate stock system; recover original SSH access and flash data |
| 12 Dec | Extract all NOR partitions; inspect U-Boot/environment/Zloader; reverse engineer RAS geometry |
| 12 Dec | Observe WPS-triggered TFTP RRQ; demonstrate custom three-flash LED diagnostic |
| 12 Dec | Validate relocated kernel using chunked shim; boot modern OpenWrt initramfs; ping and SSH |
| 12 Dec | Fix SPI probe by reducing maximum to 24 MHz; expose all eleven MTD devices |
| 12–13 Dec | Fix SDCC1 pinctrl; detect eMMC; boot direct ext4 root; verify persistence and 2.4 GHz access |
| 12–13 Dec | Archive stable v0.1.0; extract stock Quantenna firmware/tools; port `qdpc-host` to Linux 6.12 |
| 13 Dec | Enumerate PCIe endpoint; identify BAR2/BDA; no-DMA negotiation; DMA dry run; five-block transfer and terminator |
| 13 Dec | Early `FW_START` timeout; further boot/configuration experiments and QCSAPI investigation |
| 14 Dec | Build and boot v0.2.0 from eMMC; restore ath10k firmware; confirm WireGuard and dnsmasq-full |
| 14 Dec | Verify DNS ad blocking, WireGuard tunnel, default WAN route, YouTube PBR counters |
| 14–15 Dec | Discuss dashboard, sysctl tuning, local terminal/Codex workflow and optional Instagram routing |

# 16. Outstanding evidence and publication checklist

The following are the most important gaps between this detailed retrospective and a reproducible technical release. They are deliberately explicit so that future work can collect evidence instead of repeating reverse engineering or relying on assumptions.

| Priority | Missing artifact / verification | Why it matters |
|---|---|---|
| P0 | Actual boot shim `.S`, linker/build files, disassembly and memory map | Rebuild and understand the modern kernel chainload |
| P0 | Actual RAS builder source and header field/CRC specification | Generate a valid vendor-compatible recovery image |
| P0 | Exact proven TFTP server, trigger timing and flash-install commands | Recover a device reproducibly without guesswork |
| P0 | Complete stock hash manifest and original firmware version(s) | Distinguish stock from modified flash and variants |
| P0 | Exact eMMC install/rootfs artifact format and commands | Recreate persistent system safely |
| P0 | Complete v0.2.0 artifact hashes, source commits and ABI | Reproduce the latest demonstrated network build |
| P1 | Actual DTS, `generic.mk`, `02_network` and complete patch series | Review board support and eventually submit upstream |
| P1 | Full GPIO map, UART pinout/level/baud, PCB revision and photos | Electrical recovery and hardware identification |
| P1 | Original stock Quantenna firmware hash and module/tool metadata | Identify compatible endpoint software |
| P1 | All `qdpc_diag_*` module sources, build commands and raw logs | Reproduce each successful diagnostic |
| P1 | Complete BDA layout, state enum, DMA translation and start/config sequence | Finish Quantenna driver safely |
| P1 | QCSAPI call/response traces, qtn0 ring/transport validation | Establish actual firmware control and 5 GHz readiness |
| P1 | Sanitised network, DHCP, firewall, wireless, adblock and PBR config | Reproduce the real deployment and test isolation |
| P2 | Benchmarks, all-port tests, long-term stability, reboot/rollback tests | Quantify reliability and performance |
| P2 | Licensing and redistribution audit | Publish sources and permitted artifacts responsibly |

## 16.1 What to publish

A practical public repository would include this document, the actual source patches, the boot shim and builder (after reviewing ownership/licensing), a reproducible build procedure, an annotated flash/RAS layout, sanitised logs, firmware extraction instructions, checksums, versioned releases where redistribution is permitted, and an explicit tested-hardware matrix. The Quantenna driver should have its own clearly marked experimental documentation. Do not describe it as working 5 GHz support until the final data-path and radio tests pass.

## 16.2 What to keep private

Exclude original per-device NOR and eMMC dumps, ART/calibration data, bootloader environments containing device settings, MAC addresses, hardware serial identifiers, private IP topology where unnecessary, SSIDs and Wi-Fi passphrases, SSH private keys and authorisation data, WireGuard credentials, VPN account information, DNS/client logs and monitoring databases, and any proprietary firmware without redistribution permission. The original source license must be checked for each copied component, including the third-party `qdpc-host` repository. The project may publish original notes and original code under a license chosen by its author, but cannot unilaterally relicense third-party code or firmware.

## 16.3 Definition of done for a public release

A second owner with the same verified board revision should be able to start from a documented stock firmware, take their own backup, build the exact known-good release, verify hashes, follow the recovery/install sequence, boot initramfs and persistent ext4, check all supported interfaces and return to stock or the prior release using a verified method. Any hardware revision differences and unsupported features must be stated. A second-device test would be stronger evidence than repeating the procedure only on the development unit.

# 17. Source trail and glossary

## 17.1 Source trail

This document was reconstructed from the December 10–15 project conversation record, including historical terminal output and earlier assistant technical notes. Particularly useful anchors for recovering the original sources are:

- 12 December, early morning: stock flash analysis, Zloader/uImage metadata, WPS/TFTP capture and RAS reconstruction.
- 12 December, early afternoon: successful chainloader boot (`nbg6816_shim=1`), SPI clock fix, eMMC pinctrl and board integration.
- 12–13 December: stable v0.1.0 archive, stock Quantenna extraction, Linux 6.12 driver port and diagnostic work.
- 13 December, morning: BDA negotiation, DMA dry run and acknowledged firmware blocks; later boot/configuration investigation.
- 14 December, evening: v0.2.0 build and verified eMMC boot, DNS and WireGuard/PBR validation, network monitoring discussion.

Original public project references worth retaining when inspecting the local work (not independently checked in this retrospective): the OpenWrt source project at <https://github.com/openwrt/openwrt> and the reported Quantenna host driver source at <https://github.com/zhangjingye03/qdpc-host>. The local source commits and actual patch files, rather than the current state of an upstream repository, define the working port.

## 17.2 Glossary

| Term | Meaning in this project |
|---|---|
| ART | Atheros radio-test/calibration region in NOR |
| BDA | Board Data Area: shared PCIe boot/control structure in BAR2 |
| BAR | PCI Base Address Register; resource window mapped by host |
| DMA | Direct memory access; endpoint reads/writes mapped host memory |
| DSA | Linux Distributed Switch Architecture |
| DTS / DTB | Device Tree Source / compiled Device Tree Blob |
| eMMC | Embedded MultiMediaCard; persistent block storage |
| GSBI | Qualcomm General Serial Bus Interface |
| HLOS | High-level operating system region (stock kernel partition) |
| initramfs | RAM-based initial root filesystem used for bring-up/recovery |
| MTD | Memory Technology Device; raw flash partition interface |
| PBR | Policy-based routing |
| QCSAPI | Quantenna configuration/control API |
| RAS | Zyxel vendor firmware/update container |
| RGMII / SGMII | Ethernet MAC interface types |
| RRQ | TFTP read request, initiated by client |
| SDCC | Qualcomm SD/MMC controller |
| SBL / RPM | Early bootloader / Qualcomm resource power management firmware |
| TFTP | Trivial File Transfer Protocol |
| uImage | Legacy U-Boot image format |
| UCI / ubus | OpenWrt configuration and interprocess communication mechanisms |
| vermagic | Kernel module build-compatibility string |
| Zloader | Zyxel vendor boot/maintenance component inspected in stock image |

---

**Document status:** historical engineering retrospective, public redacted copy of revision 1, 15 December 2026. It records the proven port and open investigation, with explicit gaps where source or raw logs were unavailable. Update the document from the local project archive before treating it as a final public installation manual.
