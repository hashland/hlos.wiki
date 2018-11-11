The following hlos targets use the sunxi target:

* Baikal Giant B

One line upgrade with: 

`curl cdn.hashland.cc/hlos/snapshots/targets/sunxi/cortexa7/upgrade.sh | sh`


## Sd Card Layout

| start   | sector    | size  | usage                                            |
|---------|-----------|-------|--------------------------------------------------|
| 0K      | 0x0       | 8KB   | Unused, available for MBR (partition table etc.) |
| 8K      | 0x10      | 32KB  | Initial SPL loader                               |
| 40K     | 0x80      | 504KB | U-Boot                                           |
| 544K    | 0x440     | 128KB | Reserved for U-Boot environment but unused       |
| 672K    | 0x540     | 128KB | U-Boot overlay environment                       |
| 800K    | 0x640     | 224KB | reserved                                         |
| 1024K   | 0x800     | -     | Free for partitions                              |

## Partition Layout

| start   | sector   | size  | name           | usage                                    |
|---------|----------|-------|----------------|------------------------------------------|
| 2048K   | 0x800    | 5MB   | /dev/mmcblk0p1 | FAT32 Boot partition                     |
| 14336K  | 0x3800   | 256MB | /dev/mmcblk0p2 | Squashfs+F2FS overlay                    |