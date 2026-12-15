# 2.4 GHz Wi-Fi

The original project reported association and working internet via ath10k. The v0.2.0 move required restoring `board.bin` and `firmware-2.bin` to `/lib/firmware/ath10k/QCA988X/hw2.0/` from the known-good rollback. The package manifest and staged firmware availability are separate checks. Vendor/board files and unit-specific radio data need their own provenance and permission.

For a new build, identify the installed radio and existing firmware files before selecting the board data. Inspect `dmesg | grep -Ei 'ath10k|firmware|calibration'` and `iw dev`, then verify association, DHCP, DNS and sustained two-way traffic from an ordinary client. Verify your regulatory domain and have wired fallback. The early speed-test description lacks a verified unit or screenshot, so it remains unsuitable as a benchmark.
