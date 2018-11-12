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

## MAC Address

The MAC address for sunxi targets are calculated based on the Security ID (e-fuses) in the CPU which are unique and set during manufacturing. If you upgrade from a legacy image you will have another MAC address but your old MAC address will be kept on the sd-card in the u-boot overlay environment. If you ever use an empty sd-card with a fresh image this information will be lost and you will get a new MAC address based on the Security ID (which will always stay the same).

Code for generating the MAC address:

```
uint8_t mac_addr[6];
unsigned int sid[4];
int ret;

ret = sunxi_get_sid(sid);

if (ret == 0 && sid[0] != 0) {
    sid[3] = crc32(0, (unsigned char *)&sid[1], 12);

    /* Ensure the NIC specific bytes of the mac are not all 0 */
    if ((sid[3] & 0xffffff) == 0)
      sid[3] |= 0x800000;

    /* Non OUI / registered MAC address */
    mac_addr[0] = (0 << 4) | 0x02;
    mac_addr[1] = (sid[0] >>  0) & 0xff;
    mac_addr[2] = (sid[3] >> 24) & 0xff;
    mac_addr[3] = (sid[3] >> 16) & 0xff;
    mac_addr[4] = (sid[3] >>  8) & 0xff;
    mac_addr[5] = (sid[3] >>  0) & 0xff;
}
```
## Serial
There is a serial number available which is calculated based on the Security ID (e-fuses) in the CPU which are unique and set during manufacturing.

Code for generating the serial:

```
char serial_string[17] = { 0 };
int ret;

ret = sunxi_get_sid(sid);

if (ret == 0 && sid[0] != 0) {
    sid[3] = crc32(0, (unsigned char *)&sid[1], 12);

    /* Ensure the NIC specific bytes of the mac are not all 0 */
    if ((sid[3] & 0xffffff) == 0)
      sid[3] |= 0x800000;

    snprintf(serial_string, sizeof(serial_string), "%08x%08x", sid[0], sid[3]);
}
```

## U-Boot

Default boot script:

```
# read 128k starting at sector 0x440
mmc read 0x41000000 0x440 0x100;

# calculate crc checksum for the environment
crc 0x41000004 0x1fffc 0x40fffffc;

if cmp.l 0x41000000 0x40fffffc 0x1; then
	echo Found valid overlay u-boot environment, regenerating environment;
	env default -a;
	env import -b 0x41000004 0x1fffc;
fi;

setexpr boot_script_dhcp gsub : - ${ethaddr}.scr.uimg;

run bootcmd_dhcp;
run bootcmd_mmc0;

# if nothing worked, reset after one minute
sleep 60;
reset;
```
### Network boot

U-Boot will always try to boot from network first, requesting an IP address via DHCP and try to load an compiled U-Boot script from the announced TFTP server with the filename 00-11-22-33-44-55.scr.uimg where 00-11-22-33-44-55 represents the MAC address of the device.
