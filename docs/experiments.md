# Experiments and intermediate results

| Problem | Investigation and result | Evidence or next reproduction |
|---|---|---|
| Identify accepted recovery payload | WPS RRQ, repeating LED diagnostic then ABI, header and small reads | Assembly sequence (preserved in the source archive). TFTP alone did not prove execution |
| Kernel too large for HLOS | Chunk reads into stack, CRC then copy, full RAM CRC, U-Boot script handoff | Shim (preserved in the source archive). Compare release-specific lengths and hashes |
| SPI probe missing | Early 25 MHz clock, then 24 MHz | `670613d`; recheck eleven regions with a cold RAM boot |
| No eMMC in early initramfs | SDCC1 pinctrl then 48 MHz | `b97e627`, `5945a58`; compare the intermediate and persistent snapshots |
| Persistent image booted without Wi-Fi | Restore matching ath10k files from rollback | Historical v0.2.0 installation. Recheck stock driver baseline, association and DHCP |
| First Quantenna start timed out | Isolate enumeration and non-DMA negotiation, then dry run and real chunk transfer | Standalone sources (preserved in the source archive), [protocol and later fixes](pcie-reverse-engineering.md) |
| Quantenna app/control initially unreachable | Progress through rings, IRQ, bounded RX/TX, Ethernet, RPC, then real Wi-Fi; fix RX wrap | [Original tags](wifi-5ghz-quantenna.md) and `c9bcca2` |
| Late security build failed end-to-end | Host APK compile failed, a subsequent image-target invocation emitted both kernel images | [Release notes](releases.md); a complete clean rebuild remains open |
| DNS filtering missed embedded app ads | Network-layer filtering has limited visibility; retrospective discusses regional routing experiments | Historical only. No standalone Instagram improvement established |
