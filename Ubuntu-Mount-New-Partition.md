1.	Create new vdi : settings -> storage->new virtualdisk.
2.	Check if new vdi is showing on Ubuntu : df –kh ----might not show
3.	Create partition and format to fs : gparted ->chose /dev/.. ->
a.	Device->createpartition table -> select msdos/primary->… 
b.	Partition->new->give name
4.	Create /opt1
5.	Get uuid : Sudo blkid-> edit in /etc/fstab
6.	Mount opt1 
7.	 Check if files creating : touch 1
8.	copy /opt contents to new /opt1
9.	Reboot, all opt data should be moved
10.	If working delete /opt .
We can resize a partition by following this link
http://derekmolloy.ie/resize-a-virtualbox-disk/
Also, in our Ubuntu machines logicalVM is present eventhough the disk in storage shows increased size, when we do df –kh (/dev/dm-0) old size is only shown.

To change this, below commands to be used:
1.   Lsblk : shows the logicalname for (/dev/dm-0) which is “ubuntu--vg-root “
2.   sudo lvextend -L +100G /dev/hsr9kor-vg/root
3.   sudo resize2fs /dev/ubuntu-vg/root
After this df –kh, new size is shown 
