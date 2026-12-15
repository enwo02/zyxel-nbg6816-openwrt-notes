# Stock firmware and backups

Two distinct samples are accounted for. The locally retained vendor V1.00(AAWB.6)C0 file has a valid RAS container and both kernel CRCs. The stock backup reconstructed as V1.00(AAWB.0)C0 has different component lengths. [RAS format](ras-image-format.md) gives the geometry and tool.

Given a legitimate image or a verified complete NOR dump from your own device, work in an owner-only directory. Use `python3 tools/extract-nbg6816-recovery-v2.py OWN_NOR.bin NEW_STOCK_RAS.bin` for a complete 32 MiB dump. The tool writes a new local file and validates the kernel and container. Preserve the original untouched.

To obtain the original root filesystem for inspection, slice the root region at file offset `0x10000` using the big-endian length at `0x04`, then run `unsquashfs -d stock-rootfs stock-rootfs.img` in a private working directory. Identify artifacts by name and hashes before use:

```sh
find stock-rootfs -type f \( -iname '*topaz*' -o -iname '*qcsapi*' -o -name qdpc-host.ko \)
```

Inspect binaries with `file` and `readelf -l -d`. Use the exact interpreter and dependencies from your own stock firmware where required. Keep the legacy module out of the modern kernel. Artifact hashes and sizes are in the [release inventory](releases.md). Vendor firmware notices and corresponding GPL-source offers should be reviewed per exact stock version before redistribution.
