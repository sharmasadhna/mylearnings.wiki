https://www.slideshare.net/chrissimmonds/android-bootslides20


**root/:** root file system (including init, init.rc). Mounted at /.  

**ramdisk.img:** ramdisk image generated from "root/". Not used directly

**boot-imx6q.img:** composite image for i.MX 6Dual/6Quad SABRE-SD, which includes the kernel zImage, ramdisk, dtbs, and boot parameters

_Default android behaviour is to generate all ramdisk.img, boot.img, system.img, vendor.img etc.. in out_

_We can build kernel seperately (make inside kernel directory) and boot.img (make bootimage)_

![](https://github.com/sharmasadhna/mylearnings/blob/master/FlashMemLayout.JPG)
![](https://github.com/sharmasadhna/mylearnings/blob/master/Boot_Recovery_ImageFormat.JPG)
![](https://github.com/sharmasadhna/mylearnings/blob/master/BootSequence.JPG)
![](https://github.com/sharmasadhna/mylearnings/blob/master/WhatGoesWhere.JPG)

IMX6 : To create storage partitions, use MFGTool

![](https://github.com/sharmasadhna/mylearnings/blob/master/StoragePartitions.JPG)