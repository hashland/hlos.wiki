The following hlos targets use the sunxi target:

* Baikal Giant B

## Sd Card Layout

| start   | block offset | size  | usage                                            |
|---------|--------------|-------|--------------------------------------------------|
| 0K      | 0x0          | 8KB   | Unused, available for MBR (partition table etc.) |
| 8K      | 0x10         | 32KB  | Initial SPL loader                               |
| 40K     | 0x80         | 504KB | U-Boot                                           |
| 544K    | 0x440        | 128KB | Reserved for U-Boot environment but unused       |
| 672K    | 0x540        | 128KB | U-Boot overlay environment                       |
| 800K    | 0x640        | 224KB | reserved                                         |
| 1024K   | 0x800        | -     | Free for partitions                              |
