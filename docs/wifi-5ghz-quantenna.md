# Experimental 5 GHz

The topology is IPQ8064 PCIe host → Quantenna Topaz firmware → virtual Ethernet and QCSAPI → radio. The legacy tools require a compatible stock userland runtime. The local source port targets Linux 6.12 and the exact OpenWrt ABI. Review [stock extraction](stock-firmware.md), [source setup](source-references.md#quantenna) and the [PCIe reference](pcie-reverse-engineering.md) before attempting reproduction.

These are original milestones from annotated tags. They record project test outcomes, and the archive did not rerun them.

| Tag | Recorded result |
|---|---|
| `v0.1.0-build` | First successful Linux 6.12 compilation |
| `v0.2.0-boot-success` | FW_CONFIG reached |
| `v0.2.1-runtime-success` | FW_RUNNING, 9 RX descriptors and 10 MSI interrupts |
| `v0.2.2-rx-success` | 68 valid RX frames, 69 MSI interrupts, stock SSID detected |
| `v0.2.3-tx-success` | TX descriptor consumed, IPv6 reply still pending |
| `v0.2.4-roundtrip-success` | Bidirectional IPv6 neighbour discovery |
| `v0.2.5-live-dma-success` | 90 seconds, 77 RX frames and 13 TX completions, IPv6 ND unresolved in that run |
| `v0.2.6-network-success` / `v0.2.6-qcsapi-success` | Bidirectional Ethernet and ping, stock Zyxel QCSAPI communicating |
| `v0.2.7-association-success` | Wi-Fi association and ARP, RX wrap issue identified |
| `v0.2.8-wireless-success` | Bidirectional 5 GHz Wi-Fi and repeated RX ring recycling |
| `v0.2.9-background-success` / `v0.2.9-internet-success` | Background worker with controlled DMA shutdown, Wi-Fi DHCP and internet access |

The historical FW_START timeout belongs to an earlier experiment. Configuring rings/MSI before the start command and repairing the ring wrap through later revisions moved testing beyond that point. Both final tags peel to the original background-worker commit. The network firmware release v0.2.0 and Quantenna experiment tag v0.2.0-boot-success are separate version series. Long-duration stability, regulatory validation, production integration, reboot/reset consistency and compatibility across board revisions remain open.
