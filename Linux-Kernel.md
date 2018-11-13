## How to create a patch for the kernel

```
make target/linux/{clean,prepare} V=s QUILT=1
cd build_dir/target-*/linux-*/linux-4.*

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
make target/linux/update V=s QUILT=1

#rebuild package
make target/linux/{clean,compile} package/index V=s
​```
