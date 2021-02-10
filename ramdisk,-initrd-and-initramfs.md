Ramdisk:
an initial boot stage with a temporary root file-system. This root file-system can contain user-space helpers which do the hardware detection, module loading and device discovery necessary to get the real root file-system mounted.

Initial temporary boot file system is needed, because kernel loading completes with kernel module loading, but they are present on /lib/modules, but where is this? so created ramdisk (minimal temporary RFS)
 
The initrd (initial ramdisk) is a ramdisk that is mounted during bootup.

initrd and initramfs, Both used for early/basic rfs before the actual rfs is loaded.
helps kernel to finish the boot process

initrd seperate image as dir path mentioned as initrd=<som_path>initrd.img in kernel commandline; ex: in grub can be seen
initramfs is built as part of kernel image; 

If both initramfs and initrd are present : initramfs will take precedence since its part of kernel image

Reference : https://www.linux.com/learn/kernel-newbie-corner-initrd-and-initramfs-whats
