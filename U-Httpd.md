## PHP mime type patch

There is a patch for delivering PHP files with mime type text/html. The only reason for this is to support displaying a success message when you upgrade from a legacy image because hlos does not use any php.


## How to create a patch for uhttpd

```
make package/network/services/uhttpd/{clean,prepare} V=s QUILT=1
cd build_dir/target-arm_cortex-a7+neon-vfpv4_musl_eabi/uhttpd-*
​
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
make package/network/services/uhttpd/update V=s

#rebuild package
make package/network/services/uhttpd/{clean,compile} package/index V=s
​```