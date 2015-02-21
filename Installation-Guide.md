## Introduction

Wren performs most of its functionality during the boot process, so it requires Grub bootloader entries and associated options to configure each boot sequence. As such, Wren is generally expected to reside on its own dedicated (usually portable) media device.

To keep things simple, this installation guide will assume Wren is being installed to a dedicated hard disk, portable device, or virtual drive. Advanced users should be able to easily adapt these instructions to alternate install targets.

### Basic Requirements

1. A build machine (PC or virtualized equivalent) with at least 2 GB of RAM (4 GB is preferable).
  * **Virtualization:** If you are using a virtual machine, it should be configured with sufficient RAM and video memory as well as appropriate virtual machine options to run a standard Ubuntu installation. The configuration options vary slightly between virtualization suites, so you may want to research the appropriate configuration before continuing.

2. Two (2) Hard disks/virtual drives (or portable USB media equivalent).
  * A temporary hard disk (at least 7 GB) to store a base installation. This will be used to generate a *root* image.
  * A target hard disk (at least 2 GB, recommended 8 GB) for the final Wren installation.

3. An Ubuntu Desktop 14.04.1 LTS **32-bit** LiveCD (or equivalent iso image, if using virtualization).
  * This should be based on the `ubuntu-14.04.1-desktop-i386.iso` image.

4. A network connection. This will **NOT** be used until after the *root* image is created.
  * A wired Ethernet connection is preferable, but Wi-Fi can work too if you have an Ubuntu compatible wireless card (that doesn't require additional drivers).
  * **Virtualization:** If you are using a virtual machine, it should be configured to emulate a wired network connection (typically using a NAT configuration).

### Installation Notes

1. Stick with the 32-bit version of Ubuntu.
  * Has the greatest system and software compatability.
  * Runs better on older machines than the 64-bit edition.
  * The 32-bit edition assumes MBR (legacy BIOS) boot loader installation (instead of GPT/UEFI).
  * This installation guide assumes the 32-bit installer.

2. If at all possible, use a virtual machine and virtual hard drives (VirtualBox, VMWare, etc.)
  * The installation will go *much* faster.
  * You don't have to burn the Ubuntu LiveCD to disc (use the iso directly).
  * No manual system modifications are required.
  * You can keep your virtual disks around in case you want to test with them.
  * One caveat: If you decide to use external media (you should), some virtualization suites take a bit of work to boot from external media.

3. ~~The Ubuntu LiveCD does not properly support creating loop devices, which are required to use the Wren builder (*wrender*).~~ *(not entirely true, will be corrected in the next rewrite)*
  * Because of this, Wren cannot be built from within the LiveCD directly (more on this later).
  * If you already had a pre-built image set, a Wren device could be created directly from the LiveCD.

4. Do not lose the *root* image once you create it.
  * Most of the time involved in creating your *first* Wren device goes into building a pristine root image.
  * Subsequent builds (and new Wren devices) can reuse your *root* image, so they literally take only a couple of minutes to create.

## Build Your First Wren Disk

**Note:** If you already have a *root* image, you can skip most of these steps and proceed to building Wren, but you will still need to partition your target device.

The following instructions primarily describe the most complex route: using a physical machine. If you are using a virtual machine (the preferred option) note that some steps will not be required. Where possible, notes will be provided on how to perform the virtual machine equivalent steps.

### Terminology

1. **ROOT DISK** - The temporary hard drive that will be used to hold a *pristine* Ubuntu installation until a root image can be created. This device must have at least 7 GB of free storage. During device configurations we will refer to it as `/dev/sda`, but on your system it may have another name (perhaps */dev/hda*). Assume any reference to `/dev/sda` refers to the *ROOT DISK*. If it has another device path on your system, replace any references with the correct path.

2. **WREN DISK** - The target device that will hold your final installation. In your case it may be an actual hard disk/virtual drive or a portable USB device. During device configuration we will refer to it as `/dev/sdb`, but on your system it may have another name. Assume any reference to `/dev/sdb` refers to the *WREN DISK*. If it has another device path on your system, replace any references with the correct path.

3. **LIVECD** - The Ubuntu installation media. This is probably a CD you burned from a downloaded iso image. If you are using a virtual machine, you can use the iso image directly.

### Step 1 - Install the Hard Disks

1. Install the ROOT DISK as the primary drive in your system.
  * If you are using an IDE disk, attach it to the primary master cable position.
  * If you are using a SATA disk, you probably want SATA Port 0.
  * If necessary, set any required jumper pins to make this a master (or ambiguous) drive.
  * **Virtualization:** If you are using a virtual machine, create a virtual drive 7 GB in size named "root" and assign it to the first port on your virtual SATA controller (port 0).

2. If you are **NOT** using an external USB device, install the WREN DISK as a secondary drive in your system.
  * If you are using an IDE disk, attach it to the slave cable position.
  * If you are using a SATA disk, you probably sant SATA Port 1.
  * If necessary, set any required jumper pins to make this a slave (or ambiguous) drive.
  * **Virtualization:** If you are using a virtual machine and will not be using an external USB device, create a virtual drive 8 GB in size named "wren" and assign it to the second port on your virtual SATA controller (port 1).

### STEP 2 - Disconnect the Network

1. Make sure the network cable is **NOT** connected.
  * If the Ubuntu installer has access to the network it will search for additional packages and make for a longer installation, as well as potentially messing up our pristine root image.
  * If you are using Wi-Fi and it does not have a manual "Off" switch, make sure to disable Wi-Fi before starting your Ubuntu installation.
  * **Virtualization:** All virtualization suites that support networking allow virtual disconnection of the network cable. It should be set to DISCONNECTED before we begin.

### STEP 3 - Boot the Ubuntu LiveCD

1. Insert your LIVECD and boot the machine.
  * **Virtualization:** If you're using a virtual machine, assign your downloaded iso file to the virtual CD/DVD drive and then boot the virtual machine.

2. Wait for the machine to completely boot up. This may take a couple of minutes.
  * When it's ready you will be welcomed by a screen asking whether you want to "Try Ubuntu" or "Install Ubuntu".

3. "TRY UBUNTU" - Click the "Try Ubuntu" button to boot into live mode.
  * Using live mode will allow both installation of the ROOT DISK and preparation of the WREN DISK without having to reboot the machine.

### STEP 4 - Install to the Root Disk

If it pops up, close the command reference popup window. If the window won't close, try pressing the Ctrl and Alt keys simultaneously *or* press the *Windows* key twice (the "command" key on a Mac).

Once you have access to the desktop you may continue.

1. Verify that the network is DISCONNECTED.
  * If not, disconnect it.

2. Double click the "Install Ubuntu 14.04.1 LTS" icon on the desktop and wait for the installer window to open.

#### INSTALLER SCREEN: Welcome

1. Select your language (this guide assumes "English").

2. Click "Continue".

#### INSTALLER SCREEN: Preparing to Install Ubuntu

1. Ensure the green check mark appears next to the line confirming that your machine has enough "available drive space" (it should state a requirement of 6.3 GB).
  * This is the only condition that must be met to enable installation.

2. Check the box titled "Install this third-party software".
  * Checking this box enables the Flash Player plugin, MP3 playback, and installs some common device drivers your system may need down the road.
  * **Note:** The "Download updates while installing" box should be unavailable, as there should be no network connection at this point.

3. Click "Continue".

#### INSTALLER SCREEN: Installation Type

1. Select the radio button titled "Something else" near the bottom of the screen.
  * This option will allow you to customize the ROOT DISK to be used for installation.

2. Click "Continue".
  * This will bring up the configuration options.

#### INSTALLER SCREEN: Something else

1. In the top list provided, ensure the ROOT DISK (`/dev/sda`) is selected.

2. Click the "New Partition Table..." button.
  * You will receive a popup asking if you want to continue.

3. Click "Continue" to close the popup window.
  * The top list should now have an additional "free space" item listed under the ROOT DISK (`/dev/sda`) entry.

4. Select the new "free space" item listed under the ROOT DISK (`/dev/sda`).

5. Click the "+" button below the list to create a new partition in the free space.
  * A new window will pop up to configure the partition.

6. Change the value of the "Use as" box to "Ext2 file system".
  * Since this installation will later be stored as a a compressed *root* image there is no need for the heavier default Ext4 option.

7. Change the value of the "Mount point" box to "/" (without quotes).
  * This defines the new partition as the root partition.

8. Click the "OK" button to close the partition configuration window.
  * The previously generated "free space" item should now be replaced with a "/dev/sda1" item (or similar, depending on your system).

9. Ensure the box in the "Format?" column of the newly created "/dev/sda1" item is checked.

10. Ensure the "Device for boot loader installation" drop down box references the ROOT DISK (`/dev/sda`).
  * Note: There should be NO NUMBERS after the device path — just `/dev/sda` — as you want to install the boot loader to the disk itself, not a partition.

11. Click "Install Now".
  * This may open a pop up window warning you that you have not selected any partitions for use as swap space. That's intentional. Wren handles swap space on a per-session basis. If you receive this pop up window, go ahead and click "Continue".

#### INSTALLER SCREEN: Where are you?

1. Select the location you would like to be thought of as the default starting location for the device.
  * This can always be changed later on a per-user basis, so just go with what's comfortable for you.

2. Click "Continue".

#### INSTALLER SCREEN: Keyboard layout

1. Select your most commonly used keyboard layout.

2. Click "Continue".

#### INSTALLER SCREEN: Who are you?

1. Set "Your name" to "user" (no quotes, all lower case).
  * Note: This is a base device configuration that needs to work for any future user. It's best to keep it generic.

2. Set "Your computer's name" to "computer" (no quotes, all lower case).

3. Set "Pick a username" to "user" (no quotes, all lower case).

4. Set "Choose a password" to "password" (no quotes, all lower case)
  * Note: Remember, this needs to be generic and unforgettable. You can (and should) change it later on a per-user basis.

5. Set "Confirm your password" to "password" (no quotes, all lower case).

6. Ensure "Require my password to log in" is selected.

7. Ensure "Encrypt my home folder" is **NOT** selected.
  * Note: It's best to leave this unchecked. Generally it's not a good idea to encrypt the home folder for a Wren installation, as it's common practice to manipulate the user data later on and this can cause complications. If you really want your home folder encrypted, you can do it later on a per-user basis.

8. Click "Continue".

#### INSTALLER SCREEN: Welcome to Ubuntu 14.04

1. Wait for the installation to complete.
  * Since there's no network connection this should only take a few minutes.
  * The wait tile will depend on the speed of the LIVECD and the ROOT DISK.
  * When it is done, you will receive a pop up window confirming that the installation is complete. **DO NOT CLICK RESTART.**

2. Click "Continue Testing" in the confirmation window.
  * **Important:** You haven't built a root image yet and you DO NOT want to mess up the pristine installation you just created, so restarting now would be a BAD thing (the kind of "bad" that makes you start over).

### STEP 5 - Partition and Format the Wren Disk

The following instructions utilize the *GParted Partition Editor* to partition and format the WREN DISK.

For this example we are going to create a WREN DISK that meets the following criteria:

* Provides storage space that is readable by most computers
  * In case you want to move files between machines that are already running.
  * This will be the first partition on the disk, as some older operating systems expect readable data to be on the first partition.

* Provide swap space
  * In case you find yourself on a machine with less RAM than is desirable.
  * This should be enough to at least compensate for a minimal save image.

* Provides a bootable Wren installation (obviously).

* Partitions will be labeled in upper case.
  * For consistency.
  * To make their names stand out in the Wren boot options.

If you're "old school" and prefer to use *fdisk* and *parted* instead of *GParted* go on ahead. The sample template is as follows.

**Sample *WREN DISK* Partitions: Assumes 8 GB Disk**

* First Partition:
  * File System: fat32 (readable by Windows, OSX, and Linux)
  * Size: 1024 MiB (1 GiB)
  * Label: STORAGE

* Second Partition
  * File System: linux-swap
  * Size: 1024 MiB (1 GiB)
  * Label: SWAP

* Third Partition
  * File System: ext2 (doesn't kill USB flash drives as fast)
  * Size: <remaining space> (around 6 GiB)
  * Label: WREN
  * Flags: bootable

Depending on the size of your disk you may want to add more storage or swap space. Raising one or both of these options can be particularly useful if you intend to work with applications that utilize large files, such as games, video editors, 3D renderers, etc.

In any case, it's best to allow at least 4 GB of space for the *WREN* partition. The *Grub* boot loader and your base images (root, platform, initramfs, and kernel) will take up around 1 GB of that space, and it's normal for individual save files to reach 1 GB or more, even with minimal package installation.

The balance is up to you based on your needs, but the following will assume a WREN DISK, 8 GB in size, partitioned as described above.

The GParted Wren Disk instructions follow below.

#### Prepare your Wren Disk

If you are working with a physical hard disk or a virtual drive then it should already be present in the system and you can skip this step.

If you are using an external USB device, such as a "thumb drive", plug it in now. It does not need to be mounted yet, but it won't hurt anything if it auto-mounts. If Ubuntu auto-mounts the drive, just close any file explorer (*Nautilus*) windows that open up.

*GParted* will ask you to unmount the device later before making modifications. Alternately, if you see any partitions listed in *GParted* with a picture of a key next to them, you can right click and unmount them manually.

#### Prepare GParted

1. Click the Ubuntu icon in the side bar (top left corner) or press the *Windows* key (the "command" key on a Mac).
  * This will bring up a command search window.

2. Type "gparted" (no quotes) in the search box.
  * The "GParted Partition Editor" should be the only application that shows up.

3. Click the icon for "GParted Partition Editor" or, if it's the only application that showed up, simply press the Enter key.
  * After a few seconds, the GParted window should open.
  * It will probably initially display the ROOT DISK partitions.

4. Use the device selector in the top right corner to select the WREN DISK (`/dev/sdb`).
  * The primary display should update to display the content of the new disk (it will probably contain a single existing partition).

#### Create a New Partition Table

1. Ensure the WREN DISK (`/dev/sdb`) is selected in the top right corner.
  * If not, check the previous steps.

2. Click the "Device" menu, and then select "Create Partition Table...".
  * This will bring up a pop up window warning you that it will erase all contents on the disk.

3. In the pop up window, set the "Select new partition table type" option to "msdos", and click "Apply".
  * After clicking "Apply" the pop up window will close and the primary display should display a single entry for "unallocated" space.

#### Create the STORAGE Partition

1. Ensure the WREN DISK (`/dev/sdb`) is selected in the top right corner.
  * If not, check the previous steps.

2. Right click the "unallocated" entry and select "New" from the pop up menu.
  * This will bring up the new partition configuration window.

3. Set "New size (MiB)" to "1024" (no quotes).

4. Set "File system" to "fat32".

5. Set "Label" to "STORAGE" (no quotes, all upper case)

6. Click the "Add" button to close the window and create the new partition.

#### Create the SWAP Partition

1. Ensure the WREN DISK (`/dev/sdb`) is selected in the top right corner.
  * If not, check the previous steps.

2. Right click the "unallocated" entry and select "New" from the pop up menu.
  * This will bring up the new partition configuration window.

3. Set "New size (MiB)" to "1024" (no quotes).

4. Set "File system" to "linux-swap".

5. Set "Label" to "SWAP" (no quotes, all upper case)

6. Click the "Add" button to close the window and create the new partition.

#### Create the WREN Partition

1. Ensure the WREN DISK (`/dev/sdb`) is selected in the top right corner.
  * If not, check the previous steps.

2. Right click the "unallocated" entry and select "New" from the pop up menu.
  * This will bring up the new partition configuration window.

3. **DO NOT** change the "New size (MiB)" option value.
  * It defaults to use the remaining space on the disk.

4. Set "File system" to "ext2".

5. Set "Label" to "WREN" (no quotes, all upper case)

6. Click the "Add" button to close the window and create the new partition.

#### Apply Partition Changes

1. Ensure all new partition information is correct before continuing.
  * The action list at the bottom of the screen should list three (3) pending operations; one for each new partition being created.
  * All of the new partitions should be listed as "Primary Partitions" in the action list.
  * All of the pending actions should apply to the WREN DISK (`/dev/sdb`).
  * The partition formats, in order, should be: fat32, linux-swap, ext2
  * The partition names, in order, should be: STORAGE, SWAP, WREN

2. Click the green check mark button in the tool bar at the top of the window *or* select "Apply All Operations" under the "Edit" menu.
  * You will likely receive a pop up window confirming that you want to apply the pending operations; click "Apply".

3. A pop up window will display the progress of the partition creation and formatting process. Wait for it to complete and then click the "Close" button to close the pop up window.

#### Mark the WREN partition as Bootable

1. Ensure the new partitions have been created and there are no operations pending.
  * The bottom of the window should have a message along the lines of "0 operations pending"

2. Right click on the WREN partition and select "Manage Flags" in the pop up menu.
  * The WREN partition should be the third (3rd) and last partition in the list.
  * You will receive a pop up window with flag configuration options.

3. In the pop up window, check the box labeled "boot".

4. In the pop up window, click the "Close" button to close the window.
  * There is no need to apply pending operations again, as flags are set immediately upon closing the configuration window.

5. Close the *GParted* application; the WREN DISK should now be fully partitioned.

### STEP 6 - Install Grub to the Wren Disk

#### Open a Terminal Window

1. Click the Ubuntu icon in the side bar (top left corner) or press the *Windows* key (the "command" key on a Mac).
  * This will bring up a command search window.

2. Type "terminal" (no quotes) in the search box.
  * The "Terminal" application should be the first application that shows up.

3. Click the icon for "Terminal" or, if it's the first application that showed up, simply press the Enter key.
  * After a few seconds, the Terminal window should open.

#### Ensure the Target Wren Disk and Partition Device Paths

There are numerous ways in which you can determine which partition is your WREN partition. If you have followed the sample instructions up to this point, it is probably `/dev/sdb3`, but you should make sure.

There are often a number of ways to look up any single piece of information on a Linux system, and whenever possible it's best to know about as many of them as you can.

Here are a few ways to check your available partitions:

1. **blkid** - Running the `blkid` command will give you a quick overview of your existing "block device" attributes. This may require using *sudo* on your system (`sudo blkid`). Just find the line containing `LABEL="WREN"` (or whatever label name you chose for your Wren partition) and it should be prefixed with the device path you're looking for. Even better, you can provide the label directly (`blkid -L WREN`) and it will return just the matching device path. Make sure you capitalize the label name appropriately.

2. **lsblk** - Running the `lsblk` command with no options will display a list of known disks and their child partitions, along with the size of those partitions. If you know the size of your *WREN* partition, this may be sufficient. However, if you run the command using *sudo* and provide the `-f` option (`sudo lsblk -f`) you can also see the partition labels, which should immediately allow you to pick out the *WREN* partition's device path.

3. **ls** - Newer Linux systems create symbolic link shortcuts to their devices by label name to make them easier to find. It's probably the least clean way of doing things, but it's a command you're not likely to forget. You can list these symbolic links just like any other files using the *ls* command (`ls -l /dev/disk/by-label/`). You should see an entry that looks something like this — "*WREN -> ../../sdb3*" — which would denote that your target partition path is */dev/sdb3*.

From this point on we will assume a target device of `/dev/sdb` and a target partition of `/dev/sdb3` (meaning the third (3rd) partition of the */dev/sdb* device). If your Wren disk or partition had a different device path — for example, */dev/hdb* and */dev/hdb3* — then use those instead.

#### Install Grub to the Target Wren Disk and Partition

There are two aspects to installing the Grub boot loader. And entry must be written to the Master Boot Record (MBR) of the disk itself, and the configuration files must be written to the bootable partition on that disk.

For this example, we will assume a disk device path of `/dev/sdb` and a bootable Wren partition device path of `/dev/sdb3`.

1. If it's not already open, open a new *Terminal* window via the Ubuntu logo menu.
  * The following steps will be completed via the command line.

2. If any partitions on your WREN DISK are currently mounted, unmount them.
  * You can unmount mounted partitions via the side bar or by using the `umount` terminal command with the corresponding partition device paths.

3. Create a new directory named *USB* under the the *mnt* directory:
  * `sudo mkdir /mnt/USB`

4. Mount your Wren partition (`/dev/sdb3`) at the new directory:
  * `sudo mount /dev/sdb3 /mnt/USB`
  * This is where the Grub configuration files will be written.
  * You can confirm the partition was mounted with the command: `mount -l | grep ^/dev/sdb3`

5. Install Grub to the WREN DISK.
  * `sudo grub-install --force --no-floppy --boot-directory=/mnt/USB/boot /dev/sdb`
  * This step installs the Grub boot loader to the Master Boot Record (MBR) of your WREN DISK (`/dev/sdb`) and writes the Grub configuration files to your Wren partition (`/dev/sdb3`), which is presently mounted at (`/mnt/USB`), in a child directory called `boot`. The new directory will be created if it does not already exist, and a child directory named `grub` will be created inside of it to hold the configuration files.
  * If all goes well, you should receive a message along the lines of: *Installation finished. No error reported.*

### STEP 7 - Create a Root Image

Finally, before the machine can be restarted, you need to make a *root* image from your pristine installation (`/dev/sda1`) and store it to your Wren partition (`/dev/sdb3` mounted at `/mnt/USB`).

To create a basic disk image you could use a tool called `dd`, but to make a *compressed* file system image you will need a tool called `mksquashfs`, which probably isn't installed yet. That's okay, we'll just grab it from Ubuntu's repository.

#### Connect to the Network

If you have been following this guide, so far you should have been working without a network connection. Well, it's time to reconnect.

1. If it's not currently plugged in, connect your network cable.
  * If you're using Wi-Fi instead, enable it now.
  * **Virtualization:** If you're using a virtual machine, connect the virtual network adapter or re-enable networking for the virtual machine.

2. If Ubuntu doesn't automatically pick up the network connection after a few seconds, manually enable the network via the networking icon in the top bar of the screen.
  * Once networking has been enabled, you can continue to the next step.

#### Install squashfs-tools

The `mksquashfs` command is part of the *squashfs-tools* package. SquashFS is a compressed file system interaction library and image creator. It handles various types of compression, but we will be using *gzip* compression for our images, as *gzip* is handled by the kernel during the boot process and it has a fairly low decompression overhead.

1. Update the local package library:
  * `sudo apt-get update`
  * This may take a few minutes, depending on your connection speed. Just wait until it finishes.

2. Install the *squashfs-tools* package:
  * `sudo apt-get install squashfs-tools`
  * The package is less than 100 KB to download , and should install almost immediately on most connections. When it's finished you can continue on to the next step.

#### Mount the Ubuntu Installation as Read-Only

It's important that you do not accidentally tamper with your pristine installation partition before creating the image. You want your Wren boot-ups to always feel like a new, clean machine. That's why we have continued working with the LIVECD up until now. It is also why you will mount it as READ-ONLY, to avoid accidentally writing any data into it.

1. Determine the device path to your newly created Ubuntu installation by using `lsblk`, `fdisk`, or whatever tool you prefer.
  * If you have been following along with this guide, it is probably `/dev/sda1`
  * This guide will assume your pristine installation is located at device path `/dev/sda1` going forward. If not, use the correct device path.

2. Create a new directory named *ROOT* under the the *mnt* directory:
  * `sudo mkdir /mnt/ROOT`

3. Mount your pristine Ubuntu installation partition (`/dev/sda1`) at the new directory:
  * `sudo mount -o ro /dev/sda1 /mnt/ROOT`
  * The `-o ro` option tells `mount` to mount the partition as read-only.
  * You can confirm the partition was mounted with the command: `mount -l | grep ^/dev/sda1`

#### Create a Root Image with mksquashfs

Creating a compressed image is as simple as telling `mksquashfs` which device to read from and a file path to write the data into. For the sake of completeness, we will also specify that we want a *gzip* compressed file system.

1. Make a directory called "images" in your Wren partition to store the image.
  * If you have been following along with this guide, it is probably currently mounted at `/mnt/USB`. If not, mount your Wren partition.
  * For this step we will assume your Wren partition is mounted at `/mnt/USB`.
  * We will also assume your Wren partition has had Grub installed to it, and so it should contain a directory named "boot".
  * Run the following command to create the images directory:
    * `sudo mkdir /mnt/USB/boot/images`

3. Create the compressed image from the mounted pristine installation path, `/mnt/ROOT`, to a new file named `root.sfs`.
  * `sudo mksquashfs /mnt/ROOT /mnt/USB/boot/images/root.sfs -comp gzip`
  * This should take a while (if it doesn't then you did something wrong).
  * Go grab a cup of coffee and come back in 10-20 minutes.
  * When the compression is complete you can continue on to the next step.

4. Verify the SquashFS `root.sfs` image was created.
  * `ls -lh /mnt/USB/boot/images/root.sfs`
  * The file size displayed should read about "930M".

### STEP 8 - Build Wren

If you have been following the guide to this point you are most of the way there. You have installed a base Ubuntu installation to a temporary drive (ROOT DISK), prepared your final boot media (WREN DISK), and created a root image (`root.sfs`).

All that's left is to build your Wren images, place them in your Wren partition, and configure Grub to load them at boot time. Luckily, most if this is already done for you by the provided Wren files.

As previously mentioned, the LIVECD doesn't support creating loop devices. Unfortunately, loop devices are required to use the Wren builder, so we're going to have to find another working environment. If you already had Wren up and running you could do it there, but if you did then you wouldn't need this guide. If you already have a running Linux environment that may suffice as well. But if not, that's okay. If you've been following along then you have another workable environment — the pristine Ubuntu installation!

#### Shut Down the Computer

Since you've already built your *root* image, you don't have to keep that installation in a pristine, untouched state anymore. You're free to use it for anything you wish. In this case, we'll use it to build Wren and finish preparing the drive.

1. If you wish, you can manually unmount any mounted disk partitions using the `umount` command before shutting down.
  * This isn't strictly necessary, as Ubuntu should unmount them as part of the shutdown process. However, sometimes Ubuntu gets stuck in the shutdown sequence if there are additional drives mounted, so it doesn't hurt to do it yourself.
  * `sudo umount /dev/sda1`
  * `sudo umount /dev/sdb3`
  * Alternately, you can use the mount point paths (`/mnt/ROOT` and `/mnt/USB`) if you don't remember the device paths.
  * You can use the `mount` command to check for any other mounted partitions, but the above commands should cover everything this guide has asked you to mount so far.

2. Click the gear icon in the top right corner of the screen and select "Shut Down..." from the pop up menu.
  * You will receive a pop up window confirming whether you want to restart or shut down the machine. Select the "Shut Down" option on the right.

3. As the machine is shutting down it should automatically eject the Ubuntu installation CD. Go ahead and remove it, as you won't need it anymore. You may have to press *Enter* to complete the shutdown sequence.
  * **Virtualization:** If you are using a virtual machine, the CD may or may not remove itself from the virtual system. Check and make sure it has been removed from the virtual CD/DVD drive after the virtual machine has stopped.

#### Boot the Machine

At the beginning of this tutorial it was recommended that you install the ROOT DISK in the primary/master/port0 cable position. That was to allow it to become the default boot media for your system.

However, if your WREN DISK is an external USB device then your system may try and use that as the primary boot device. In case, you should remove it before you begin.

1. If your WREN DISK is an external USB device, **disconnect** it.

2. Ensure there is no CD in the CD/DVD drive.

3. Make sure the network cable is connected or Wi-Fi is enabled.
  * You will need a network connection to download the Wren source code.

3. Start up the machine.
  * It should boot into your new (but temporary) Ubuntu installation.

4. Log in as the "user" user with the password "password".
  * These values assume you created the guide-recommended generic user and password.
  * **Virtualization:** At the time of this writing, some virtualization suites have a problem detecting the appropriate screen size and will only render the screen 640x480. This can make things difficult, so if it bothers you, perform the following (hack):
    * Open the Ubuntu menu and run a program called `xdiagnose`.
    * Enable "Extra graphics debug messages" and "Boot display messages".
    * Click "Apply".
    * Click "Close".
    * Restart the computer (virtual machine).
    * The screen should be a more normal resolution upon reboot.
    * If you receive graphical corruption on the welcome screen, just restart the machine again.

#### Download the Wren Source Code

There are a number of ways you can go about getting the Wren source code. You could install `git` and check out the repository, and that could be worthwhile down the road if you think you want to work on Wren, but it's not necessary right now. We don't need (or want) the history for a quick build.

You could also open a web browser, visit the [Wren GitHub page](https://github.com/trynd/wren) and download a zip archive of the latest version. But even that takes longer than it should. Everything else is going to happen on the command line, so let's grab the source from there as well, using `wget`.

1. Use the Ubuntu menu in the top left corner of the screen to run the "terminal" application.
  * Type "terminal" (no quotes) in the pop up menu search box and hit the *Enter* key.
  * Alternately (and much simpler), you can open a terminal in Ubuntu by pressing the Ctrl+Alt+T keys (control+option+T on a Mac).

2. Change to your "Desktop" directory.
  * `cd ~/Desktop`

2. Use the `wget` command to download the Wren source code.
  * `wget https://github.com/trynd/wren/archive/master.zip`

3. Unzip the source code.
  * `unzip master.zip`
  * This will extract the Wren source code into a local directory named "wren-master"

#### Prepare the Wren Source Code

1. Change to the Wren source code directory.
  * `cd wren-master`

2. Delete any *git* associated files, as this source directory will be copied into the final Wren platform image.
  * You can find them with the command: `find . -name \\.git*`
  * You can delete them individually using the `rm` command, or all at once by using the longer command: `find . -name \\.git* -exec rm -rf {} \;`

#### Install the Wren Builder Requirements

It's tempting at this point to try and build the Wren source code. But your system may not be ready yet, and the source directory definitely isn't.

We need some of the same tools to build Wren as Wren itself needs to run correctly, so let's try and deal with them both at the same time.

Part of Wren's build process requires installing a few packages, but those packages aren't distributed with the Wren source code, so you're going to have to download them yourself. That's okay, though, because Ubuntu can take care of that for you (assuming you're building this on the same distribution that will be running on your Wren image, Ubuntu 14.04.1 LTS if you're following this guide).

For the sake of this guide, we will assume you're using the same distribution as your *root* image is using and that that distribution is Ubuntu 14.04.1 LTS. If this is not the case, you will have to download and place your "install" packages manually.

1. Change to the "install" directory within your Wren source directory.
  * `cd install`

2. Update your Ubuntu package list.
  * `sudo apt-get update`

3. Download Wren's required packages. You can find them listed at the bottom of the `setlist` file in the Wren source directory, but for quick reference here, they are `squashfs-tools` and `btrfs-tools`. Download them with the following command.
  * `sudo apt-get download squashfs-tools btrfs-tools`

#### Prepare the Build Machine

Only one of the above packages is required by the Wren builder. That's `squashfs-tools`, as it needs to be able to read your previously built *root* image. If you don't already have it installed on your build machine — and you don't if you've been following this guide all along — then you will have to install it.

1. There's no reason to go downloading it again if you already have it, so it's best to check. Run the following command to see if `squashfs-tools` is currently installed:
  * `apt-cache policy squashfs-tools`

2. If the previous command says "Installed: (none)" the you need to install it. If that's the case, go ahead and install the package that you already downloaded with the following command (which avoids having to define the package version):
  * `sudo dpkg -i squashfs-tools_*`

3. Verify that `squashfs-tools` installed successfully.
  * `apt-cache policy squashfs-tools`
  * It should now list a version number on the "Installed:" line. If so, you're ready to build Wren.

4. If you are still in the "install" directory, change back to the Wren source directory.
  * `cd ..`

#### Build Wren

The Wren builder, `wrender`, builds a *platform* image based on the *root* image you created earlier. It also rebuilds the *initramfs* image (*initrd.img*) containing Wren's boot scripts and extracts a copy of the *kernel* image (*vmlinuz*) to make it available before the *root* image has been mounted during the boot process. It will place all of these images (except for the *root* image) in a directory named "build". So, the only option that `wrender` *requires* is a path to your *root* image.

**Note:** `wrender` will actually create a "build" directory as a child of whatever directory you are in when you run the `wrender` command. Call `wrender` from another location if you want the build directory created elsewhere, or provide the destination directory manually via the `-d` option. Run `wrender -h` for full usage details.

If you're following along with this guide, you should have stored your *root* image in your Wren partition, so if you're using an external USB device to hold your Wren installation, you should connect that device and UNMOUNT it before proceeding. You will manually mount your Wren partition to a convenient location in the following steps.

You should still have a terminal session open from the previous steps. If not, open a terminal and change to the Wren source directory before your begin.

1. Create a `/mnt/WREN` directory to act as your Wren partition mount point.
  * `sudo mkdir /mnt/WREN`

2. Mount your Wren partition. For the sake of this guide, we'll assume its device path is `/dev/sdb3`. If not, use the correct path for your system.
  * `sudo mount /dev/sdb3 /mnt/WREN`

3. Run the Wren builder. This **requires** root permission (*sudo*).
  * `sudo ./wrender -r /mnt/WREN/boot/images/root.sfs`
  * Part way through the build process, during the "INSTALL" step, you will be asked if you want to remove all Grub 2 files from /boot/grub. Use the arrow keys to select `<Yes>` and hit the *Enter* key to continue.
  * If the build completes successfully, the last output line will read "Done." and the new images will be in the newly created "build" directory.

**IMPORTANT NOTE:** If you decide to perform another build, make sure you DELETE the "build" directory (if it exists in the Wren source directory) before you begin. The entire Wren source directory is copied into the final *platform* image. You don't want to store old images within new images.

#### Prepare the Wren Partition to Boot

Assuming you followed the build steps above you should have three (3) image files in a "build" child directory of your current directory. These images need to join the *root* image in the `boot/images` directory on your Wren partition. The following assumes you are in the Wren source directory and you mounted your Wren partition at `/mnt/WREN`.

Additionally, you'll need to provide Grub and Wren configuration files to tell Grub where the images are located and let Wren know what to do with them. That process is easy enough, as sample files are provided with the Wren source in the "copy/grub" and "copy/etc" directories.

1. Copy the images from the build directory to your Wren partition.
  * `sudo cp build/* /mnt/WREN/boot/images/`

2. Copy the sample Grub configuration file to your Wren partition.
  * `sudo cp copy/grub/grub.cfg /mnt/WREN/boot/grub/`

3. Make a directory to store the Wren configuration files on the Wren partition.
  * `sudo mkdir /mnt/WREN/boot/conf`

4. Copy the Wren configuration files to the Wren partition.
  * `sudo cp copy/etc/*.conf /mnt/WREN/boot/conf/`

5. Change to the Wren partition's image storage directory.
  * `cd /mnt/WREN/boot/images`

6. Create symbolic links to the *kernel* and *initramfs* images
  * `sudo ln -s vmlinuz-* vmlinuz`
  * `sudo ln -s initrd.img-* initrd.img`

The symbolic links aren't strictly required. You could have renamed the files instead, but then you wouldn't know their version numbers at a glance. Alternately, you could have updated your Grub configuration file to point to them with their version number, but that requires quite a bit of manual editing and can be a pain to manage later.

### STEP 9 - Boot Wren

If you've followed the guide to this point you should now have a fully bootable WREN DISK. Congratulations!

**SHUT DOWN THE MACHINE.**

* If you built to an external USB device and your build machine is USB bootable then you may be able to just restart your machine to boot up Wren. How you boot from USB may depend on your computer's startup configuration.
* If you are using a physical build machine and you used two physical hard disks for this guide, then you will want to unplug the temporary ROOT DISK and ensure that your WREN DISK is in plugged in to function as the primary master drive.
* **Virtualization:** If you are using a virtual machine, just remove the ROOT DISK's virtual drive from the virtual SATA controller.

**TURN ON THE MACHINE.**

Once you've successfully booted your new Wren installation, you will be greeted with the Grub boot loader and a set of boot options corresponding to the Grub configuration file you copied to your Wren partition earlier. Once you reach this screen you can continue.

**Note:** You will only have 10 seconds before Grub boots the default configuration, *Wren (New)*. You can use the down arrow key if you would like to boot using another option set, but for the initial boot we're just going to use the default.

1. Press the *Enter* key to boot the default configuration, *Wren (New)*, or wait 10 seconds for it to boot automatically.
  * Wait for the boot sequence to complete and you should be greeted with the standard Ubuntu boot screen.

2. Log in as the "user" user with the password "password".
  * These are the generic values used during the root installation.

3. Congratulations! You're now running on your new Wren installation!

## Use Your New Wren Installation!

Now that you have Wren up and running, you can use Linux as you normally would, but there's one key difference. Anything you do or save will disappear when the machine is shut down or restarted. That's because everything you do is only stored to RAM unless you ask it to be copied to disk.

To save your data for later use you will need to write files to your STORAGE partition (if you created one), which should be readable on any modern operating system, or use Wren's save script to create a save image.

For further usage details, see the [[Usage]] page in the wiki.

## Wren GUI

For an interactive GUI (graphical user interface) to monitor and maintain your Wren installation, check out the [Wren GUI](https://github.com/trynd/wren-gui) project.
