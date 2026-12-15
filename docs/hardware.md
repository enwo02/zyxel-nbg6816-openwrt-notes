# Hardware

| Component | Identification | Evidence |
|---|---|---|
| Model | Zyxel ARMOR Z1, NBG6816 | Board DTS in [patch 1](source-references.md#openwrt) |
| CPU | Qualcomm IPQ8064, dual ARMv7 cores, nominal 1.4 GHz | DTS, stock CPU inventory and retrospective |
| RAM | 512 MB nominal. DTS describes `0x42000000` + `0x1e000000` bytes | Source. Linux-visible memory can be smaller |
| NOR | 32 MiB SPI NOR on GSBI5. Chip model awaits a probe log or package photo | Source and backup size |
| eMMC | SDCC1, product `004G90`, 3,866,624 KiB stock user area | Historical boot, stock block inventory |
| Switch | QCA8337 at MDIO address `0x10` | Source |
| 2.4 GHz | QCA988X/hw2.0 firmware layout, ath10k | Historical deployment and package configuration |
| 5 GHz | Quantenna Topaz family, PCI ID `1bb5:0008` | Driver and historical enumeration |

DTS connects switch port 0 to GMAC1 with RGMII and 1000 ps RX/TX delays, and port 6 to GMAC2 with SGMII and the PLL enabled. Ports 1–4 are LAN, port 5 WAN, and internal PHY addresses 0–4 correspond to ports 1–5. Both CPU links are fixed 1 Gbit/s full duplex.

Reset is GPIO54, WPS GPIO65, both active low. SPI chip select uses active-low GPIO20. eMMC mapping is in [eMMC](emmc.md). The shim controls the LED through `0x00801090` and bit 1 of the corresponding I/O register. Physical header orientation, board revision, DRAM chip, NOR chip part number and RF package markings remain open.
