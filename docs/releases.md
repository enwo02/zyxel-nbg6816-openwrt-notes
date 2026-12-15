# Historical releases and artifacts

The dates and statuses below come from the original artifacts, source and historical notes. The full archive has retrospective metadata tags. The original source and experiment refs are identified separately below.

| Line | Source and build | Status |
|---|---|---|
| Firmware v0.1.0 | OpenWrt 25.12.6 family, Linux 6.12.112, original tag `v0.1.0` → `32d31143299ca95e655fce35bff586b8c40209cb`. Full config and installed packages in `configs/` | Persistent ext4, Ethernet and 2.4 GHz reported working. Feed revisions and original toolchain lock unlocated |
| Firmware v0.2.0 | `r33311-981c978eff`, Linux 6.12.112, ABI `1df14b72a2e5cb83383726671144e979`. VM candidate source `7015213d2ef759f2046c4c18a67cc72b105f4272`, captured config, feeds and target manifest | Initramfs and persistent image hashes independently reproduced from recovered VM uImages, archived shim source and the private RAS template. Full clean OpenWrt build and embedded revision reconciliation pending |
| Quantenna v0.2.9 experiment | Original background and internet tags → `d4964988a1589e997d26a6c9aab0919b87248107`, Linux 6.12.112 family | Prototype tested DHCP and internet access according to original tags. Exact repeatable runtime/ABI recipe needs validation |
| 15 December security build | Same OpenWrt VM tip plus the two untracked-at-build backports (preserved in the source archive). Two ELF build IDs retained separately | Full build failed at host APK compilation; a subsequent image build emitted and packaged both kernels. Device deployment unverified for this archive |

Use [build](openwrt-port.md), [installation](installation.md) and [rollback](uart-and-recovery.md) together. This reference includes checksums for identification. Firmware images require separate redistribution and artifact-content review.

The [SHA-256 catalog](firmware-checksums.txt) identifies the release data by its original project-relative paths. Stock vendor AAWB.6 firmware file SHA-256 is `b21224a4b5f2b410b97a9757135499e3a5cec5d0190abcacb7d7f4de722850ad`. The original Quantenna runtime/tool archive and image are owner extraction inputs. The full legacy Quantenna Git bundle checksum is maintained locally because it contains inherited vendor payloads. The maintainer archive preserves the original local source in an incremental bundle.

| v0.2.0 uImage | Recovered VM input SHA-256 | Copied payload CRC32 | Appended DTB |
|---|---|---|---|
| Initramfs | `b27cec42335efe6be2cefa0164c76ce370625ceca46d9a16e4e8fe292399f536` | `0x91208cbc` over padded input | Offset `0x919880`, 30,333 bytes |
| Persistent | `bfc6b163ff7a8717016f96e0b5b946eaa69a63191dfc3d09496e55a62a059aa3` | `0x8709b97b` over padded input | Offset `0x3a5930`, 30,333 bytes |

The private stock-chainload template SHA-256 is `5fbfc019ff75716eab503f16f3330b6198702b046df5b5cdfb64f1e95c13d9eb`. The AAWB.0 stock recovery reconstruction is a distinct image with SHA-256 `d082b6ab2fb92c44b01fd53a7e0d45740891e4226f31c36325969fade2e616c6`.

## Late build

The full build exited 2, the subsequent copy check exited 1, and the dedicated image build exited 0. See [offline evidence](evidence.md).
