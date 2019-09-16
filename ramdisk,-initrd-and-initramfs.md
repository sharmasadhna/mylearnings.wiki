Ramdisk:
A ramdisk is a set of blocks that gets copied to an allocated chunk of memory, then treated as a block device. A normal filesystem is created on the ramdisk. 
The initrd (initial ramdisk) is a ramdisk that is mounted during bootup.

initrd and initramfs, Both used for early/basic rfs before the actual rfs is loaded.
helps kernel to finish the boot process

initrd seperate image as dir path mentioned as initrd=<som_path>initrd.img in kernel commandline; ex: in grub can be seen
initramfs is built as part of kernel image; 

If both initramfs and initrd are present : initramfs will take precedence since its part of kernel image

Reference : https://www.linux.com/learn/kernel-newbie-corner-initrd-and-initramfs-whats
