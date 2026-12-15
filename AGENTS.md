# Using this reference

You are resuming work on the Zyxel ARMOR Z1 **NBG6816**. Read [the technical record](technical-record.md) before inspecting hardware or planning a build.

- Decide whether the task is board support, boot/recovery, Quantenna, or networking. Find the matching baseline and last demonstrated result.
- Label claims by evidence type. A checked file or source statement, an original hardware test report, and a hypothesis have different weight.
- Use the cited public upstream sources. Archive-only hashes identify the maintainer's local commits and artifacts. Ask for a reviewed source excerpt if the current question needs one.
- Repeat an old experiment only when it tests a new board, a regression, or a specific remaining uncertainty.
- Resolve electrical voltage, board revision, partition map and backup/rollback ownership before any live recovery work. Seek explicit approval for flashing, storage writes, loading a DMA driver or changing a live deployment.
- Record new results with hardware revision, exact source, hashes or configuration, test conditions and pass/fail outcome. Keep credentials, raw backups, and vendor binaries private.
