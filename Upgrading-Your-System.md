# Wren - Upgrading Your System

While it's not a daily operation, occasionally you'll want to upgrade your Ubuntu installation's kernel and associated packages. Normally this is a simple operation handled via `apt` and a system reboot. However, because Wren uses compressed images during the boot process, a separate copy of the *kernel* and *initramfs* images need to be stored separately. It is these copies that are referenced in Grub's configuration file and used to initiate the boot sequence.

This guide will briefly cover the process of performing a package-based system and kernel upgrade, including how to manually copy and update the necessary configurations.

## Preparing for an Update

Before you update your system, make note of your current active save capacity and usage. The simplest way to do so is via the command `df -h`. Its output should contain a line that looks something like this:

`/dev/mapper/vg_wren-lv_save  2.0G  158M  1.8G   9% /mnt/wren/04-save`

In the above example, 2.0G represents the current active save size; 158M of that space has been used and about 1.8G of space remains.

Before performing a major system update you'll want to make sure you have at least 1.0G of free space in your active save volume. If not, make sure you have the available RAM and/or swap space using the command, `free -m`, and then use Wren's `increase-save-size.sh` script to increase your working data capacity.

See the [[Wren Usage Guide|Usage]] for more details on the `increase-save-size.sh` script.

Additionally, since Wren typically runs entirely in memory, you may want to ensure you have as much free RAM as possible. On Ubuntu and other similar distributions you can clear unnecessary RAM storage with the following command:

```
sudo sh -c 'echo 3 >/proc/sys/vm/drop_caches'
```

## Upgrading Your System Packages

A normal system upgrade is typically performed with the following commands:

```
sudo apt-get update
sudo apt-get upgrade
```

**Note:** The above commands should be performed before performing a "distribution upgrade" (which will include any kernel updates).

### Copying the initramfs Image

At this point you may want to save to disk before continuing. If so, it's important to know that updating your system packages will often rebuild the system's *initramfs* image (`initrd.img`). This image is stored in your running system's boot (`/boot/`) directory.

Don't worry, Wren's boot scripts are carried forward into this new image, but it's important to make sure a copy of the file makes it back onto your Wren partition any time the image rebuilt to keep it up to date with your system packages.

**Note:** You DO NOT want to overwrite the `initrd.img` file in your Wren partition's `boot/images/` directory, as that image is required to boot "New" Wren instances.

To save your current machine state use Wren's `save.sh` script. You can read more about how to use the save script in [[wren's Usage Guide|Usage]].

**Note:** To save space in your save image, you may want to remove apt's downloaded package files before saving by using the command: `sudo apt-get clean`.

The `save.sh` script will create a directory under your Wren partition's `boot/save/` directory, named after your save configuration, and store a file system image there named `save.2fs`. However, the save configuration's directory can also store other files, such as an updated *initramfs* or *kernel* image.

So let's say you saved your machine state using the following command:

```
sudo /etc/wren/save.sh -s testuser
```

...in that case you should now have a directory on your Wren partition accessible at `/mnt/wren/00-device/boot/save/testuser/` that contains a single file names `save.2fs`.

If you list the contents of your system's `/boot/` directory, you should see a file named something like *initrd.img-3.13.0-32-generic*. Copy that file into your save directory; i.e.:

```
sudo cp /boot/initrd.img-3.13.0-32-generic /mnt/wren/00-device/boot/save/testuser/
```

**Note:** If you haven't already updated your Grub configuration file to include an entry for your save image, you can do so with Wren's `update-grub.sh` script. See [[Wren's Usage Guide|Usage]] for more details on how to use `update-grub.sh`.

At the time of this writing, the `update-grub.sh` script isn't yet smart enough to pick up on new *initramfs* images in a save directory, so you'll have to manually update your Wren partition's Grub configuration (`boot/grub/grub.cfg`) with a path to the new *initramfs* image on the "initrd" line as follows:

```
menuentry "Wren (Load Save: testuser)" {
    linux /boot/images/vmlinuz-3.13.0-32-generic root=LABEL=WREN wren-save=testuser
    initrd /boot/save/testuser/initrd.img-3.13.0-32-generic
}
```

That's it! The next time you boot up, Grub will load the *initramfs* scripts from the `initrd.img` file in your save directory.

## Upgrading the Kernel

When you're ready for a distribution upgrade, run the following command:

```
sudo apt-get dist-upgrade
```

Assuming the distribution upgrade included a kernel update, you'll have to copy the new *kernel* (`vmlinuz`) and *initramfs* (`initrd.img`) image files to your save configuration directory.

### Copying the initramfs Image

For details on copying the *initramfs* image, see the "Copying the initramfs Image" section under "Upgrading Your System Packages".

### Copying the Kernel Image

**Note:** Copying the *kernel* image (`vmlinuz`) is a *very* similar process to copying the *initramfs* image. This guide will assume you've already read and understand the "Copying the initramfs Image" section.

Before copying the *kernel* image, make sure you have saved your machine state.To save your current machine state use Wren's `save.sh` script. You can read more about how to use the save script in [[wren's Usage Guide|Usage]].

**Note:** To save space in your save image, you may want to remove apt's downloaded package files before saving by using the command: `sudo apt-get clean`.

Your *kernel* images are stored in your system's `/boot/` directory. If you list the directory contents (`ls -l /boot/`) you will probably see a couple of *kernel* images; e.g:

```
-rw-r--r-- 1 root root  5820336 Jul 22 15:24 vmlinuz-3.13.0-32-generic
-rw------- 1 root root  5833648 Dec 15 17:27 vmlinuz-3.13.0-44-generic
```

Your newly installed kernel should be the one with the highest version number; in this case `vmlinuz-3.13.0-44-generic`.

To allow Wren to boot using the new kernel, you'll need to copy that file, as well as the associated *initramfs* image (`initrd.img`) into your save directory; i.e (assuming a save name of "testuser"):

```
sudo cp /boot/vmlinuz-3.13.0-44-generic /mnt/wren/00-device/boot/save/testuser/
sudo cp /boot/initrd.img-3.13.0-44-generic /mnt/wren/00-device/boot/save/testuser/
```

**Note:** If you haven't already updated your Grub configuration file to include an entry for your save image, you can do so with Wren's `update-grub.sh` script. See [[Wren's Usage Guide|Usage]] for more details on how to use `update-grub.sh`.

At the time of this writing, the `update-grub.sh` script isn't yet smart enough to pick up on new *kernel* or *initramfs* images in a save directory, so you'll have to manually update your Wren partition's Grub configuration (`boot/grub/grub.cfg`) with paths to the newly copied *kernel* image (on the "linux" line) and the newly copied *initramfs* image (on the "initrd" line), like so:

```
menuentry "Wren (Load Save: testuser)" {
    linux /boot/save/testuser/vmlinuz-3.13.0-44-generic root=LABEL=WREN wren-save=testuser
    initrd /boot/save/testuser/initrd.img-3.13.0-44-generic
}
```

If you would like to retain boot access to the old kernel in case something goes wrong, you can create a secondary Grub configuration entry for the old kernel as in the example below (this example assumes you had a previous *initramfs* image in your save directory):

```
menuentry "Wren (Load Save: testuser - Kernel: 3.13.0-32-generic)" {
    linux /boot/images/vmlinuz-3.13.0-32-generic root=LABEL=WREN wren-save=testuser
    initrd /boot/save/testuser/initrd.img-3.13.0-32-generic
}
```

That's it! Next time you boot up, Grub will load the new *kernel* and *initramfs* images from your save directory.

**Note:** You can check your currently running kernel version at any time using the command: `uname -r`
