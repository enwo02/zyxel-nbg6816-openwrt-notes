# Source and artifact map

A local Git identifier below identifies a point in the maintainer's archive. A public upstream pin identifies a checkout anyone can inspect. For reconstructions, keep the source, compiler configuration, generated kernel, wrapper and device test as separate evidence.

## OpenWrt

Public starting point is [OpenWrt v25.12.6](https://github.com/openwrt/openwrt/tree/v25.12.6), peeled commit `64900e756efa667774214f9c6b17c113222e01f7`.

| Local revision | Relevant change |
|---|---|
| `eb2aaa494c` | Initial NBG6816 DTS, Ethernet and device profile |
| `670613dca6` | SPI clock reduced to 24 MHz |
| `b97e62791a` | SDCC1 pinctrl and bus enablement |
| `5945a58edaeeea54cb00176124cd495de2b47289` | eMMC speed capped at 48 MHz |
| `32d31143299ca95e655fce35bff586b8c40209cb` | Original v0.1.0 tag and persistent 2.4 GHz baseline |
| `7015213d2ef759f2046c4c18a67cc72b105f4272` | PCIe0 enabled. Candidate v0.2.0 source baseline. |

Compare the board DTS under `target/linux/ipq806x/files-6.12/arch/arm/boot/dts/qcom/`, OpenWrt's `base-files/etc/board.d/02_network`, `image/generic.mk` and `config-6.12` for the board delta. The private archive keeps the full source patch series, original refs, generated shim assembly, OpenWrt package selections and build manifests. The v0.2.0 wrapper reproduction used saved uImages and the private template. The emitted revision `981c978eff` remains unexplained by the recovered checkout. [Release evidence](releases.md)

## Quantenna

Compare the public [qdpc-host upstream base](https://github.com/zhangjingye03/qdpc-host/tree/330ea08c39cd4512401cdde3f32022f210f08140) at `330ea08c39cd4512401cdde3f32022f210f08140`. Use its source and honor component licenses. The upstream tree also includes binary files with different redistribution considerations.

For host transfer and transport behavior consult `src/common/qdpc_init.c`, `qdpc_pcie.c`, `topaz_vnet.c` and `src/include/ruby_pcie_bda.h`. The local `linux-6.12-port` tip is `ac4977b3e1c8e2ff221aeba5817943f888b475c9`. The maintained experimental baseline for this record is `d4964988a1589e997d26a6c9aab0919b87248107`, whose `src/diagnostic/qdpc_diag_bootcfg.c` carries the staged firmware, rings and runtime checks. Both original v0.2.9 success tags point there. [Protocol](pcie-reverse-engineering.md) · [original milestone names and outcomes](wifi-5ghz-quantenna.md)
