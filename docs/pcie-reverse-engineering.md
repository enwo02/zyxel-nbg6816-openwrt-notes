# Quantenna PCIe and BDA

Historical enumeration saw endpoint `0000:01:00.0`, ID `1bb5:0008`, with 64 KiB BAR0 at `0x08000000` and BAR2 at `0x08020000`. Query your unit with `lspci -nn`, `lspci -vv -s 01:00.0` and the device’s sysfs `resource` file. Runtime BAR addresses can vary. Source identifies BAR0 as SYSCTL, BAR2 as BDA, and the BDA as shared MMIO with explicit readbacks after posted writes.

| BAR2 offset | Width | Source field or meaning |
|---:|---:|---|
| 0x00, 0x02 | 16 each | BDA length, version |
| 0x04 | 32 | Boot state |
| 0x08, 0x0c | 32 each | DMA mask, DMA offset |
| 0x10 | 32 | Flags |
| 0x14, 0x18 | 32 each | Image block address, block size |
| 0x1c, 0x20 | 32 each | Endpoint-to-host, host-to-endpoint IRQ status |
| 0x24 | 32 | MSI address |
| 0x98, 0x9c | 32 each | RC RX descriptor base, count |
| 0xa0, 0xa4 | 32 each | RC TX descriptor base, count |
| 0xa8–0xaa | 8 each | Endpoint link, RC link, RC MSI enabled |
| 0xac | 32 | Pointer to next-packet storage in host memory |
| 0xb0 | structure | Request field |

Read the full `src/include/ruby_pcie_bda.h` and the `BUILD_BUG_ON` checks in `src/diagnostic/qdpc_diag_bootcfg.c` from the [source bundle](source-references.md#quantenna). In particular, `0xac` is a pointer field. The initial zero reads at `0x74–0x80` give no evidence about fields being unused.

The later diagnostic agrees endianness, writes and verifies the negotiated offset `0xbe000000` and checks mask `0xbfffffff`. It accepts host DMA ranges `0x42000000..0x5fbfffff`, computes the image endpoint address with unsigned 32-bit addition and rejects addresses outside the mask. It does not silently mask an out-of-range address. The historical `0x47800000` → `0x05800000` example is consistent with that computation. Use DMA addresses allocated by the Linux DMA API and complete ownership/synchronization before permitting endpoint access.

| Phase | Host → expected endpoint state |
|---|---|
| Negotiation | HOST_RDY `0x07` → TARGET_RDY `0x11` |
| Target image boot | TARGET_BOOT `0x12` → LOAD_RDY `0x03` |
| Start transfer | HOST_LOAD `0x08` → EP_RDY `0x0b` |
| Data blocks and zero-length terminator | BLOCK_RDY `0x0a` → BLOCK_DONE `0x09` |
| Finalize | BLOCK_END `0x0c` → LOAD_DONE `0x04` |
| Start firmware after ring/MSI configuration | FW_START `0x05` → FW_CONFIG `0x0d` |
| Optional runtime bring-up | FW_RUN `0x06` → FW_RUNNING `0x0e` |

The 4,198,869-byte stock image yields four 1 MiB blocks, a 4,565-byte tail and a zero-byte terminator. The uImage's declared payload is 4,190,677 bytes. The diagnostic protocol transfers the full file. Earlier no-DMA negotiation, dry-run address translation and firmware transfer were separate validation steps. A successful BDA handshake does not establish QCSAPI.

The experimental code manages PCI regions, maps DMA, validates BDA fields and descriptor ownership, and introduces bounded polling, RX recycling, explicit ring wrap and controlled shutdown. Some timeouts and error recovery remain prototype behavior. Test reset, teardown, DMA revocation and repeatability before any persistent use.
