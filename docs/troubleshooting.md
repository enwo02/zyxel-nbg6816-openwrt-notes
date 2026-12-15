# Troubleshooting by layer

| Symptom | Check first |
|---|---|
| No recovery RRQ | Ethernet link, static IP, exact model, WPS timing, packet capture |
| RRQ, then timeout | Serve `ras.bin`, correct address, checksum, UDP transfer ports and completed blocks |
| Shim blinks repeatedly | Map the blink count to stages in the assembly (preserved in the source archive) |
| OpenWrt boots without MTD | Compare SPI cap, chip select and partition declaration |
| No `mmcblk0` | Compare SDCC1 mux, drive strengths and clock limit |
| Kernel cannot mount root | Check direct-device ext4, built-in drivers and matching RAS/ABI |
| ath10k fails boot | Verify QCA988X board and firmware path, then calibration source |
| PCIe endpoint unavailable | Check original DTS/PCIe0 and enumerate before testing BDA |
| VPN handshake but no match | Check current route, DNS nftsets, source policy and IPv6 behavior |

Keep raw router logs private. Share selected, sanitized boot events and the exact source revision and module ABI. Reproduce errors on a spare device before proposing bootloader, flash, network or DMA changes.
