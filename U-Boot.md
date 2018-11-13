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

​```