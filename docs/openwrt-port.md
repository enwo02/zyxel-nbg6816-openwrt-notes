# Build and source reconstruction

The commands below describe the historical source archive layout. They require the corresponding port files, build configuration and owner-supplied template. The [source map](source-references.md) identifies these inputs.

Use a Linux build host with enough scratch storage and the [OpenWrt build prerequisites](https://openwrt.org/docs/guide-developer/build-system/install-buildsystem). Install Clang with ARM target support, LLD, LLVM objcopy and Python 3 for image packaging. The verified target is `ipq806x/generic`, profile `zyxel_nbg6816`, kernel family 6.12 and observed Linux version 6.12.112.

Recover original Git refs using [OpenWrt source instructions](source-references.md#openwrt). For v0.1.0 switch to tag `v0.1.0` and start from `configs/v0.1.0.config`. For the v0.2.0 reconstruction switch to `networking/wireguard` and use the captured `configs/config.buildinfo` and `configs/feeds.buildinfo`. Confirm the final config against the full VM snapshot and output package manifest.

```sh
cp "$ARCHIVE/configs/feeds.buildinfo" feeds.conf
./scripts/feeds update -a
./scripts/feeds install -a
cp "$ARCHIVE/configs/config.buildinfo" .config
make defconfig
make download -j4
make -j4 V=s
```

Use the actual recovered feed pins for a v0.2.0 reconstruction. The v0.1.0 feed pins were not recovered, so these later feed pins are only a starting point for that version. Save output version, feeds, config, build logs, package manifest, toolchain versions and hashes. Verify the package set and especially built-in MMC and ext4 support before persistent boot.

Expected target outputs include `openwrt-ipq806x-generic-zyxel_nbg6816-initramfs-uImage`, `...-uImage` and a rootfs tarball. The archived binaries went through the custom RAS builders. Place the private stock-chainload template at `work/stock-chainload.bin`. Verify it against the release inventory. The template includes stock vendor data. The builders verify that the archived assembly reproduces the template shim before changing layout and boot arguments.

```sh
cd "$ARCHIVE"
python3 tools/build-openwrt-chainload.py work/stock-chainload.bin \
  bootshim/bootshim-chainload-test.S PATH_TO_INITRAMFS_UIMAGE work/ram
python3 tools/build-persistent-root-chainload.py work/stock-chainload.bin \
  bootshim/bootshim-chainload-test.S PATH_TO_PERSISTENT_UIMAGE work/persistent
python3 tools/inspect-openwrt-ras.py work/ram/ras-openwrt-initramfs-test.bin
```

The early integration script (preserved in the source archive) and 25 MHz DTS snapshot (preserved in the source archive) are historical evidence. Use the Git history for the working port. The 24 MHz workaround is also preserved as an offline DTB patcher. The security build used the separate late kernel changes (preserved in the source archive); treat them as a separate build tree with its own ABI and vendor template.

Exact fresh-source reproduction is pending a clean build, the missing stock-chainload packing recipe, build-revision reconciliation and archive byte comparison. See [release evidence](releases.md).
