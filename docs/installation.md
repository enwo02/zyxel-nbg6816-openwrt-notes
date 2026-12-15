# Installation and rollback on a spare NBG6816

Review the [use-at-your-own-risk notice](../README.md) before following the historical workflow. It may contain errors or differ from what your unit requires.

1. Confirm the exact board model and stock version. Have isolated Ethernet, uninterrupted power, the owner’s verified stock archive and a correctly identified recovery artifact.
2. At stock boot, record `/proc/mtd`, `/proc/partitions` and version. On a trusted wired link, capture each verified MTD device read-only over authenticated SSH to a new mode-0700 workstation directory. Use `ssh "$ROUTER" 'cat /dev/mtdN' > "$BACKUP/mtdN.bin"` only after mapping the actual N. Validate each length, hash it and combine in verified offset order if making a complete NOR image. Capture the eMMC user area separately while quiescent or offline. Preserve boot-area backups and ART locally.
3. Prepare the matching initramfs RAS and follow [WPS/TFTP](uart-and-recovery.md) only with physical recovery access. Verify board ID, command line, management Ethernet, NOR geometry, eMMC detection and radio prerequisites.
4. Initialize and populate the internal eMMC user area only after validating the block device and protecting its original contents. See [eMMC](emmc.md) for the recorded filesystem contract and the outstanding verification gate. The exact first-install format and restore transaction still needs a sacrificial-device rehearsal.
5. Put the matching persistent RAS into the recovery path and verify ext4 root, ABI, Ethernet, 2.4 GHz, DNS, and persistence. Reconfigure Wi-Fi and VPN from your own credentials, device settings and region. Use [network checks](networking.md).

**Do not use generic sysupgrade or write raw boot areas as a shortcut.** If persistent boot fails, return to the checksum-verified initramfs via the same wired recovery path. Restore a compatible prior persistent RAS only with its matching rootfs and preserved data. A return to stock also requires the original unit’s stock data and a validated restore plan. A RAS root/kernel restore alone cannot recreate the other NOR regions or user data.
