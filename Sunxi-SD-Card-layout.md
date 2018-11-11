| start   | size  | usage                                            |
|---------|-------|--------------------------------------------------|
| 0       | 8KB   | Unused, available for MBR (partition table etc.) |
| 8       | 32KB  | Initial SPL loader                               |
| 40      | 504KB | U-Boot                                           |
| 544     | 128KB | Reserved for U-Boot environment but unused       |
| 672     | 128KB | U-Boot overlay environment                       |
| 800     | 224KB | reserved                                         |
| 1024    | -     | Free for partitions                              |
