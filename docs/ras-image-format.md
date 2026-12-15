# Zyxel RAS image format

The stock extractor (preserved in the source archive) and OpenWrt builder (preserved in the source archive) implement these fields. Lengths and checksum slots are big-endian unsigned 32-bit.

| Offset | Meaning |
|---:|---|
| 0x00 | Root component checksum |
| 0x04 | Root component length |
| 0x08–0x27 | Version field, NUL-terminated within 32 bytes |
| 0x28 | Vendor header checksum |
| 0x2c | Eight-byte product tag `NBG6816\0` |
| 0x6c | HLOS component checksum |
| 0x70 | HLOS component length |
| 0x10000 | Root component start |
| 0x10000 + root length | HLOS component start |

Sum each byte of the relevant component including its padding, then repeatedly fold carries above bit 15 into the low word. For the header, do this over the first `0x800` bytes after replacing the checksum slot at `0x28` with the four bytes at offset zero. Fields the builders preserve from the template remain uninterpreted. Bounds are 26 MiB root and 2 MiB HLOS, with lengths in multiples of 2 KiB for the recovered containers. Stock and OpenWrt builders use different padding strategies. Legacy uImages have a 64-byte header, magic `0x27051956`, CRC32 of the header with bytes 4–7 cleared, and CRC32 of the declared unpadded payload.

| Sample | Root length | HLOS offset | HLOS length |
|---|---:|---:|---:|
| Vendor AAWB.6 | 0x1731000 | 0x1741000 | 0x1a1000 |
| Reconstructed AAWB.0 | 0x1621800 | 0x1631800 | 0x1a2000 |
| v0.2.0 initramfs | 9,572,352 bytes | 9,637,888 | 1,712,128 |
| v0.2.0 persistent | 3,854,336 bytes | 3,919,872 | 1,712,128 |

In the vendor sample the root is SquashFS and HLOS contains the kernel. In the custom sample root contains the modern kernel with appended NBG6816 DTB and HLOS contains an ARM standalone uImage shim. File offsets differ from physical NOR offsets. Verify with the offline inspector (preserved in the source archive) before considering a hardware test.
