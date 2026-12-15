# Selected evidence

## Stock inventory

Excerpt from the retained stock hardware capture. Device identifiers, environment and network state are omitted.

```text
Processor       : ARMv7 Processor rev 0 (v7l)
processor       : 0
processor       : 1
CPU implementer : 0x51
CPU part        : 0x04d
Hardware        : ZyXEL NBG6816 board
16340000-16340fff : uartdm_resource
  16340000-16340fff : msm_serial_hsl
179        0    3866624 mmcblk0
```

## Offline archive verification

- The original stock recovery RAS was extracted again from the retained 32 MiB NOR concatenation. It matched the stored AAWB.0 recovery image byte-for-byte. The separate AAWB.6 vendor sample also passed vendor and kernel checksum tests.
- All five custom RAS image files across the original firmware and late security builds validated for container sums, both uImage CRCs, expected load/entry points and the NBG6816 DTB. A truncated copy was rejected.
- The original v0.2.0 packaging scripts recompiled the stock template shim and reproduced both Mac release images using the VM's recovered uImages. The matching image hashes are in the [release catalog](releases.md). The generated shims (preserved in the source archive) provide the exact chunk counts, CRC constants and command lines.
- Both private archival incremental bundles restored original refs onto their required base histories in disposable repositories. The JavaScript dashboard model suite passed four tests.

## Late kernel build

The full build returned 2 at the host APK compile stage, the subsequent copy check returned 1, and the dedicated image build returned 0. See the [exit records](releases.md#late-build). The image-stage log recorded `mkimage -A arm -O linux -T kernel -C none -a 0x42208000 -e 0x42208000` for both artifacts. Independent boot confirmation is outstanding.
