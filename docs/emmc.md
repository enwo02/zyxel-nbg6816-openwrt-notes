# eMMC bring-up and persistence

The first RAM-based Linux boot lacked `mmcblk0`. Commit `b97e627` introduced the SDCC1 controller and pinctrl, then `5945a58` capped it at 48 MHz. The source configures an eight-bit non-removable device. The shared mux group is GPIO38–47, data/command are 10 mA with pull-up, and GPIO42 is the 16 mA pull-down clock pin. The historical device reported product `004G90` and separate 2 MiB boot hardware areas.

The persistent command line is `root=/dev/mmcblk0 rootfstype=ext4 rootwait rw nbg6816_shim=1`. Persistent ext4 uses the entire eMMC user area. `rootfs.tar.gz` contains a filesystem tree. Create an ext4 filesystem on the verified, unmounted user area only on a spare unit after both backups validate, then extract the matching archive with root ownership and permissions preserved into the mounted filesystem. Keep boot0 and boot1 untouched. Verify the archive format, device path, filesystem health, install completeness and sync/unmount before changing NOR. This is the recovered design and the procedure still needs first-install validation.

Read-only checks after boot:

```sh
cat /proc/cmdline
cat /proc/partitions
awk '$2 == "/" {print}' /proc/mounts
df -h /
uname -r
```

The original session reported a marker persisting across a reboot. Schedule any further reboot, and run the test on a spare unit over Ethernet.
