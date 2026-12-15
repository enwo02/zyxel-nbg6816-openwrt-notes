# SPI NOR layout

The committed DTS corroborates these offsets and lengths. Stock labels and MTD numbering are historical. Match labels, sizes and offsets on the target unit before reading device nodes. The custom DTS marks stock partitions read-only from Linux.

| Typical MTD | Label | Start | Length | End exclusive |
|---|---|---:|---:|---:|
| 0 | SBL | 0x000000 | 0x100000 | 0x100000 |
| 1 | RPM | 0x100000 | 0x040000 | 0x140000 |
| 2 | u-boot | 0x140000 | 0x080000 | 0x1c0000 |
| 3 | env | 0x1c0000 | 0x010000 | 0x1d0000 |
| 4 | ART | 0x1d0000 | 0x010000 | 0x1e0000 |
| 5 | HLOS | 0x1e0000 | 0x200000 | 0x3e0000 |
| 6 | dualflag | 0x3e0000 | 0x010000 | 0x3f0000 |
| 7 | header | 0x3f0000 | 0x010000 | 0x400000 |
| 8 | romd | 0x400000 | 0x100000 | 0x500000 |
| 9 | rootfs_data | 0x500000 | 0x100000 | 0x600000 |
| 10 | rootfs | 0x600000 | 0x1a00000 | 0x2000000 |

The early DTS and Downloads snapshot requested 25 MHz. Source commit `670613d` lowered GSBI5 SPI NOR to 24 MHz. The historical probe recovered all eleven regions after that change. Clock generation versus signal timing remains unresolved. SBL, RPM, U-Boot, environment and ART are essential to recovery. Keep the original recordings private and associate them with their physical unit.
