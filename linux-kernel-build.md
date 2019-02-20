**Set the kernel config:**


                  make -j$PROC ARCH=$ARCH CROSS_COMPILE=$CROSS_COMPILE defconfig

**build kernel image:**


                  make -j$PROC ARCH=$ARCH CROSS_COMPILE=$CROSS_COMPILE <uImage/bzImage/ none: by default wil build the kernel image>

**To build kernel, with same version of kernel on running machine:**

#vi .config >>

                  CONFIG_LOCALVERSION="<minor no of kernel version of running machine>"

                  CONFIG_LOCALVERSION_AUTO=n

#vi scripts/setlocalversion >>

                  if $short; then

                  #       echo "+"

**build kernel modules:**


                  make -j$PROC ARCH=$ARCH CROSS_COMPILE=$CROSS_COMPILE modules

**Copy kernel modules to a directory:**


                  make -j$PROC ARCH=$ARCH CROSS_COMPILE=$CROSS_COMPILE modules_install INSTALL_MOD_PATH=<~DIR>

**If modprobe of new Module failing  with: <module>:** disagrees about version of symbol module_layout;

**How to check module_layout of a module:** 

                  #modprobe --dump-modversions module.ko | grep module_layout 

**Reason of failure:**

With kernels built with the CONFIG_MODVERSIONS, the version number can differ, but the layout of the data structures must be the same.With this option, in addition to the headers, modules need to be compiled against the proper Module.symvers; module_layout : is set in ~/kernel_dir/.Module.symvers;

**Solution:** 

#vi .config >>

                  CONFIG_MODVERSIONS=n

