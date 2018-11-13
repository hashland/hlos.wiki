## sunxi spi flash support

In mainline U-Boot there is currently very basic support for the internal SPI flash (basicly only loading U-Boot from it). There is however a WIP `clk` branch in the [denx git repository](http://git.denx.de/?p=u-boot/u-boot-sunxi.git;a=shortlog;h=refs/heads/clk) which integrated the full SPI flash driver model for U-Boot.

This is however not used at the moment because we will wait until this branch is mainlined.

Config to use it:

```
CONFIG_SPI=y
CONFIG_SUN6I_SPI=y
CONFIG_SPI_FLASH=y
CONFIG_SPI_FLASH_MACRONIX=y
CONFIG_DM=y
CONFIG_SPL_DM=y
CONFIG_DM_SPI=y
CONFIG_DM_SPI_FLASH=y
CONFIG_DM_RESET=y
CONFIG_RESET_SUNXI=y
CONFIG_CLK=y
CONFIG_SPL_CLK=y
CONFIG_CLK_SUNXI=y
CONFIG_CLK_SUN8I_H3=y
CONFIG_CMD_SF=y
CONFIG_CMD_SPI=y
CONFIG_CMD_FLASH=y
​```

## How to create a patch for U-Boot

```
make package/uboot-sunxi/{clean,prepare} V=s QUILT=1
cd build_dir/target-arm_cortex-a7+neon-vfpv4_musl_eabi/u-boot-baikal_giant_b/u-boot-*

# apply all patches
quilt push -a

# put one patch on top
quilt new platform/900-ARM-dts-baikal-giant-b.patch

# add files you want to modify
quilt add xxx

# or edit files directly
quilt edit xxx

#After the changes are finished, they can be reviewed with the quilt diff command.
quilt diff

#If the diff looks okay, proceed with quilt refresh to update the 010-main_code_fix.patch file with the changes made.
quilt refresh

#To move the new patch file over to the buildroot, run update on the package:
make package/uboot-sunxi/update V=s

#rebuild package
make package/uboot-sunxi/{clean,compile} package/index V=s
```
