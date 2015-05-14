Version 5.1.1-p1 and later includes support for ext4 formatted SD Cards.
Please note that you can not simply plugin an SD Card in your phone and reformat it using ext4: This will not work due to AOSP limitations and SE-Linux.

This small guide will show you how to correctly reformat and SD Card for use with the AOSP Build for Yuga.

### Step 1: Formatting the SD Card
This step requires a Linux PC (or an OSX or Windows Computer with e2fsprogs installed).
Please note that you can *not* format the SD Card on your phone as the included mke2fs binary lacks LFS support and will therefore fail to format anything bigger than 2GB.

So, the first step is to change the first partition of your SD Card to type 83 via fdisk, cfdisk or whatever you like to use.

Example using `fdisk`
```
# fdisk /dev/sdz   # <-- change this to your sd-card blockdev
Welcome to fdisk (util-linux 2.21.2).

Changes will remain in memory only, until you decide to write them.
Be careful before using the write command.


Command (m for help): t             <--- switches into partition edit mode
Selected partition 1                <--- selects first partition
Hex code (type L to list codes): 83 <--- changes it to 83 = linux

Command (m for help): w             <--- writes changes to disk
The partition table has been altered!

Calling ioctl() to re-read partition table.
Syncing disks.
```

The partition type has now been correcred: You can now format the card using mkfs.ext4:
```
# mkfs.ext4 -m 0 /dev/sde1 
```

Note the `-m 0` parameter: This will instruct mkfs.ext4 to *not* include any space reservation: Doing this would be a waste on the SD Card