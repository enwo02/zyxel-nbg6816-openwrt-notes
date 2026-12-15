# Detailed engineering reference

Start with the [ten-second overview](../README.md) and the [technical summary](../technical-record.md). Pick a chapter when you need exact values, failure modes or evidence. **Source-derived**, **offline-validated**, **historically reported**, and **open** findings have different weight. Use the evidence trail before interpreting a recovered result as a new observation.

| Track | Chapters |
|---|---|
| Hardware and flash | [Board and interfaces](hardware.md), [NOR map](flash-layout.md), [stock artifacts and extraction](stock-firmware.md) |
| Boot and recovery | [Boot ABI and shim](bootloader.md), [RAS checksums](ras-image-format.md), [UART and WPS/TFTP](uart-and-recovery.md), [installation and rollback gates](installation.md) |
| OpenWrt and storage | [Board port and build record](openwrt-port.md), [eMMC](emmc.md), [2.4 GHz](wifi-2ghz.md) |
| 5 GHz | [PCIe, BDA and DMA](pcie-reverse-engineering.md), [radio milestones through v0.2.9](wifi-5ghz-quantenna.md) |
| Network and dashboard | [Deployment designs and verified behavior](networking.md) |
| Evidence and experiments | [Source refs](source-references.md), [release provenance](releases.md), [offline checks and build outcomes](evidence.md), [successful and failed experiments](experiments.md), [troubleshooting](troubleshooting.md), [timeline](project-history.md) |
| Earlier retrospective | [Redacted historical reading copy](retrospective.md), [section-by-section corrections](retrospective-review.md) |

The historical appendix retains the longer reasoning and original dead ends. Start from the revised chapters when the two disagree. The published-style reference contains engineering documentation and factual summaries. It uses source paths and hashes to identify evidence without bundling the underlying private or third-party artifacts.
