# Zyxel ARMOR Z1 (NBG6816) engineering handoff

This reference preserves the decisions and experimental results behind an independent NBG6816 OpenWrt port. Its purpose is to let the next developer or coding agent begin at the last useful result. It contains no installable firmware. Confirm the label says **NBG6816** before transferring findings to another unit.

> **Use at your own risk.** The code and documentation are provided as is. They may contain errors or may not apply to your router. Following these notes can leave the router unusable or erase data. Verify your hardware and recovery plan before making changes. To the extent permitted by law, the author makes no warranties and accepts no liability for damage, downtime, data loss, or other losses arising from use of or reliance on this material.

1. Read [the technical record](technical-record.md) for the boot chain, flash layout, board changes, Quantenna protocol and evidence.
2. Read [AGENTS.md](AGENTS.md) when handing the project to a coding assistant.
3. Pick the track you need, then consult the pinned upstream projects and continue at the listed open question. Local experiment commit IDs serve as provenance anchors for the maintainer's full archive.

The original router booted Linux 6.12.112 and ran OpenWrt from eMMC with DSA Ethernet and working 2.4 GHz. Separate 5 GHz experiments reached client association, DHCP and internet access. Production integration and a second-unit recovery exercise remain open.

The reference describes the tested architecture and historical outcomes. Obtain vendor components from your own legitimate firmware copy and preserve original backups for your unit. The archive maintainer keeps the original source and full evidence separately. The original text in this export is available under the [MIT License](LICENSE). Linked upstream projects retain their own terms.
