The following hlos targets use the sunxi target:

* Baikal Giant B

One line upgrade with: 

`curl cdn.hashland.cc/hlos/snapshots/targets/sunxi/cortexa7/upgrade.sh | sh`


## Sd Card Layout

| start   | sector    | size  | usage                                                                |
|---------|-----------|-------|----------------------------------------------------------------------|
| 0K      | 0x0       | 8KB   | Unused, available for MBR (partition table etc.)                     |
| 8K      | 0x10      | 32KB  | Initial SPL loader                                                   |
| 40K     | 0x80      | 504KB | U-Boot                                                               |
| 544K    | 0x440     | 128KB | U-Boot environment overlay (will be merged with default environment) |
| 672K    | 0x540     | 352KB | reserved                                                             |
| 1024K   | 0x800     | -     | Free for partitions                                                  |

## Partition Layout

| start   | sector   | size  | name           | usage                                    |
|---------|----------|-------|----------------|------------------------------------------|
| 2048K   | 0x800    | 5MB   | /dev/mmcblk0p1 | FAT32 Boot partition                     |
| 14336K  | 0x3800   | 256MB | /dev/mmcblk0p2 | Squashfs+F2FS overlay                    |

## MAC Address & Serial Number

The MAC address & serial number for sunxi targets are calculated based on the Security ID (e-fuses) in the CPU which is unique and set during manufacturing. If you upgrade from a legacy image you will have a different MAC address but your old MAC address will be migrated and kept on the sd-card in the u-boot overlay environment. If you ever use an empty sd-card with a fresh image this information will be lost and a new MAC address based on the CPU Security ID will be generated (which will always stay the same).

This generated MAC address will be properly marked as private MAC address (which can be identified by having the second least significant bit of the most significant byte set, e.g. begins with 02:) because the sunxi devices do not have a OUI (Organizationally Unique Identifier).

[Here](https://github.com/hashland/hlos-packages/blob/master/sunxi-siddump/files/sunxi-siddump.c) is the reference code where you can see how the MAC address and serial number are derived from the CPU Security ID (e-fuses).


## U-Boot

Default boot command:

```
# read from mmc 128k starting at sector 0x440
mmc read 0x41000000 0x440 0x100;

# calculate crc checksum for the environment (starting at offset +4)
crc 0x41000004 0x1fffc 0x40fffffc;

# if crc was valid regenerate U-Boot environment and overlay this environment
if cmp.l 0x41000000 0x40fffffc 0x1; then
	echo Found valid overlay u-boot environment, regenerating environment;
	env default -a;
	env import -b 0x41000004 0x1fffc;
fi;

# set boot script filename to mac address (replaced : with -). e.g. 02-11-22-33-44-55.scr.uimg
setexpr boot_script_dhcp gsub : - ${ethaddr}.scr.uimg;

# try boot via network
run bootcmd_dhcp;

# try boot from mmc
run bootcmd_mmc0;

# if nothing worked, reset after one minute
sleep 60;
reset;
```
### Network boot

U-Boot will always try to boot from network first, requesting an IP address via DHCP and try to load an compiled U-Boot script from the announced TFTP server with the filename 02-11-22-33-44-55.scr.uimg where 02-11-22-33-44-55 represents the MAC address of the device.
