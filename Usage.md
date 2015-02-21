**OUT OF DATE**

**-- Pending Update For Version 0.2.0 --**

**Wren 0.2.0 uses the `wren` control script for all externally accessible functionality.**

-

Most of Wren's functionality occurs before the operating system (OS) has fully booted. But there are are few utility scripts you'll need to handle in-memory data and to write that data back to disk when you want to save your progress. Additionally, Wren comes with a few more utility scripts designed to make some common tasks easier.

Before you start handling data within the OS, you might also want to consider how that memory is going to be used to begin with. You should know how to use Wren's boot options from the Grub boot loader to fully take advantage of Wren's startup features.

## Utility Scripts

In a running Wren instance, the utility scripts are accessible in the `/etc/wren` and `/etc/wren/tools` directories.

* **/etc/wren/save.sh** - This script lies at the core of Wren's save functionality. It copies changed files across the entire file system, so root permissions are required to run this script (use `sudo`).

  By default, the `save.sh` script will try to use the same save file used during the boot sequence. If none was specified it falls back to the platform default location, which simply uses the save name "save".

  It accepts a file name to use as a save image. A new file instance will be created if it doesn't already exist.

  A more common and convenient way to use `save.sh` is to pass a save name with the `-s` option.

  Run `sudo /etc/wren/save.sh -h` for more details.

* **/etc/wren/increase-save-size.sh** - This script increases the current active save data storage (RAM-based logical volume) capacity by the "LVM save size increment" value as defined in `boot/conf/platform.conf` on the bootable Wren partition.

  The default LVM save size increment is **1 GiB**.

  **Note:** This only increases the alloted space in memory to hold active save data. It does not affect the size of stored save images (those are automatically calculated).

  **Warning:** Always ensure that there is enough available RAM before using this command (try using the commands `free -m` and `du -h`). It is *very* easy to accidentally increase your active save capacity to more RAM than is actually available on the system without immediately noticing there's a problem. This is because *sparse* files are used to create the in-memory storage, so the alloted memory isn't actually used until you fill it with files. This is a quick way to crash or hang the running OS, so it is recommended to only increase the save size when it becomes necessary.

* **/etc/wren/update-grub.sh** - The purpose of this script is to write a new `grub.cfg` file to replace the one in `boot/grub/` on the Wren partition when the system is updated — for example when a new save is created, additional drivers are installed, or the kernel is updated.

  `update-grub.sh` prints to standard output. This is useful to verify the output before storing the configuration. You can use the redirection operator (`>`) to redirect the output configuration to a file.

* **/etc/wren/tools/enable-root.sh** - By default, the *root* account is disabled in modern Ubuntu installations. It is expected that an administrative user will be created and will gain root access when required via the `sudo` command. But what happens if you want to rename or otherwise alter the administrative account on a single-user system?

  The `enable-root.sh` script prompts for a new root password and then enables the *root* account. This allows you to log out of the administrative account and log in as root to make alterations to the administrative account.

  It is recommended you disable *root* when changes are complete. See `disable-root.sh` below.

* **/etc/wren/tools/disable-root.sh** - This tool disables the *root* account. The *root* account is disabled by default on modern Ubuntu distributions, but it may be enabled using the `enable-root.sh` script (see above) to perform administrative account modifications.

  It is recommended you use this script to disable the *root* account when administrative account modifications are complete.

* **/etc/wren/tools/rename-user.sh** - This script can be used to rename a user on the machine. The user's home directory is also updated to match the new username. This is particularly useful for a Wren installation, as a generic user name is typically used for Wren *root* image creation.

  This command must be run with root permissions.

  The required (and only accepted) arguments are the old username and a new username.

  **Note:** Only the username is updated. If you want to update the user's "full name" (which is displayed on Ubuntu's graphical login screen), you also need to run the *chfn* command as follows: `chfn -f "new full name" username`

  **Note:** If you are renaming the only administrative user account on the machine, you should enable the root account (see `enable-root.sh` above), log out of the administrative user, log into the *root* account, perform the rename, log out of the root account, log back in as the administrative user, and disable root (see `disable-root.sh` above).

## Grub Options

If you've never used Grub before — aside from maybe seeing it pop up during your normal boot sequence — then you may not be aware that you can provide additional boot parameters from this point. The kernel and your OS can take cues from these options, and Wren can too.

When a Wren installation's Grub boot menu pops up, it will probably look something like this:

```
*Wren (New)
 Wren (New With Swap)
 Wren (New To RAM)
 Wren (New To RAM - Remove Media)
 Wren (New - TEST MODE - Log All - No Boot)
```

If you don't do anything, it will boot the default option — the one with the asterisk (\*) — after a default duration of 10 seconds. You can press the `Esc` key or the *up/down arrow* keys at any time to stop automatic boot and give yourself some time to further examine the boot options.

If you want to know more about what a particular boot option will do, you can press the `e` key to view the actual underlying boot options.

### Example: The "Wren (New)" Option

As a quick example, let's take a look at the default options for *Wren (New)*:

```
setparams 'Wren (New)'

        linux /boot/images/vmlinuz root=LABEL=WREN wren-skip-save
        initrd /boot/images/initrd.img
```

Let's quickly break that down.

#### setparams

The `setparams` line effective just acts as a label here, letting you know the configuration name.

#### linux

The `linux` line is used to designate the location of the kernel image (*vmlinuz*). In this case there are two additional options provided.

* **root** - The `root` option is used to designate which device partition contains the root file system to use for booting the OS. In this case the partition is designated by using the partition label (*LABEL=WREN*), so it will look for a partition with a label of "WREN" to mount as the root volume. The `root` option can alternately be defined using a partition's specific device path or its UUID.

* **wren-skip-save** - This is the first Wren-specific option you'll encounter. The `wren-skip-save` option simply tells Wren to ignore any user-saved data images it might encounter and just boot a fresh installation using the *root* and *platform* images — thus the "New" designation on the `setparams` line. This doesn't mean you can't save your work, just that this particular boot instance won't look for any saved data.

This line may be edited to add or remove Wren boot options. See the sections below for further details on available options.

#### initrd

The `initrd` line is used to designate the location of a cpio compressed image containing *initramfs* scripts. This image holds configuration files to load appropriate drivers, startup packages, and in our case the Wren boot scripts. Options from the `linux` line are made available to these *initramfs* scripts, which is how Wren picks them up.

### Example: Wren's "TEST MODE" Option

Now let's take a look at the last one; Wren's TEST MODE boot option.

```
setparams 'Wren (New - TEST MODE - Log All - No Boot)'

        linux /boot/images/vmlinuz root=LABEL=WREN wren-skip-save wren-test-mode
        initrd /boot/images/initrd.img
```

It looks almost exactly like like the "Wren (New)" boot option. The only differences are a different `setparams` label and the addition of a `wren-test-mode` option appended to the `linux` line.

* **wren-test-mode** - This option, as the name suggests runs Wren's *initramfs* scripts in test mode. All commands are logged to the console and then, instead of booting the OS, it drops to the initramfs console (*BusyBox*).

  If everything worked as expected, you can simply type `exit` at the initramfs prompt to continue booting the OS. More importantly, however, if something broke or did not work as expected, you can scroll back through the most recent logged commands (using `shift+pageup`) and see where the problem may have occurred.

  Hopefully you don't need the `wren-test-mode` option very often, but it's good to know it's there if you do.

### Example: The "Wren (New With Swap)" Option

The "Wren (New With Swap)" option effectively works just like the plain "New" option, but it has an additional parameter — `wren-swap` — which provides a device partition (using the same syntax as the `root` option) to use as swap space.

This is useful if you are are booting on a machine with limited RAM and you expect to want or need more working memory. This becomes critically important when you are loading a large save image and you know the machine may not have enough RAM to handle it.

### Example: "New To RAM" and "Remove Media" Options

The remaining standard selectable boot options on a new Wren installation are "Wren (New To RAM)" and "Wren (New To RAM - Remove Media)". Under the hood they respectively use the additional options `wren-to-ram` and `wren-unmount`.

* **wren-to-ram** - This option tells Wren to copy its *root* and *platform* images into memory before beginning the boot process. This is advantageous if you want to be able to unmount and remove the boot media at a later point.

  Since the images are copied to RAM, the only necessary tie to your boot device is if you wanted to save your work. When you're not in the middle of a save you can add and remove the boot disk (unmount it first) whenever you need to.

  The notable down side to using the `wren-to-ram` option is that the *root* and *platform* images will take up additional space in RAM. If you are working on a machine with plenty of extra memory this option can significantly speed up system read performance from these images.

  **Note 1:** This may add as much as 1-2 minutes to your machine's boot time (depending on the speed of your boot media). On average nearly 1 GB of data needs to be copied to RAM.

  **Note 2:** If you used the `wren-swap` option, or manually loaded a swap partition using the `swapon` command, and the swap partition is on the same device as the Wren installation, make sure to disable the swap partition using the `swapoff` command before unmounting and removing your Wren device.

* **wren-unmount** - This option acts the same as `wren-to-ram`, but it assumes you want to remove the boot media BEFORE booting the OS. `wren-unmount` copies the required images into memory, syncs the I/O buffer, unmounts the boot partition, and prompts for device removal before proceeding to boot the OS.

  Wren's unmount feature is particularly useful if you need to boot up more than one machine in quick succession. It has the same caveats as the `wren-to-ram` option, and one additional caveat. You should not use the `wren-unmount` option with the `wren-swap` option if the WREN and SWAP partitions are on the same device. If you do, you could hang the system when the swap partition disappears.

### Additional Grub options

The following options are less commonly used, but you should know they exist if you decide to experiment with further developing the Wren project.

Additional details on these options can be found in the comments provided in the `conf/boot.conf` file of the Wren source tree.

* **wren-skip-\*** - This encompasses the previously mentioned `wren-skip-save` option as well as two others: `wren-skip-root` and `wren-skip-platform`.

  All three are **disabled** by default.

  These additional options respectively allow Wren to skip attempting to mount the *root* and *platform* images. This is typically only useful if you are building custom images that incorporate the contents of the two images into a single shared image file.

* **wren-\*-to-ram** - This encompasses three options: `wren-root-to-ram`, `wren-platform-to-ram`, and `wren-save-to-ram`.

  `wren-root-to-ram` and `wren-platform-to-ram` are **disabled** by default.

  `wren-save-to-ram` is **enabled** by default.

  Enabling `wren-to-ram` or `wren-unmount` automatically enables all three options.

  The first two respectively tell Wren to load the *root* and *platform* images into RAM before mounting them. The last one, `wren-save-to-ram`, tells Wren to copy the contents of the save image into memory. It can be disabled with `wren-save-to-ram=0`. If `wren-save-to-ram` is disabled, the save image will be mounted directly, negating the necessity to manually save to disk. However, it also makes it much more difficult to scale up the size of the save image if more working space is required.

  **Note:** Disabling `wren-save-to-ram` should only be performed by experienced Wren users who fully understand the dangers and ramifications.

* **wren-save** - This option is used to specify a "save name" in the format `wren-save=name_of_save`. Save names correspond to the names of directories in the `boot/save` directory (as defined in `boot/conf/device.conf`) on the Wren partition. Usually this option is automatically generated by the utility script *update-grub.sh*, which scans for save content stored to the boot media. It may also be specified manually if you know the name of a specific save you would like to load.

  If no value is assigned, a default save name of "save" is used (as defined in `boot/conf/platform.conf`). It is recommended to use an alternate name for your saves, but the default is used in case the Wren installation is used for a single purpose.

  If the `wren-skip-save` option is not used and the `wren-save` option is not provided, Wren will look for a save image using the default save name. If the corresponding save directory is not found, loading the save will simply be skipped as if `wren-skip-save` was enabled.

  **Note:** The save directory can store more than just a user save image. If *root* or *platform* images are found in the save directory, they will be used instead of the default images in `boot/images`.

* **wren-swap-time** - This option specifies how long (in seconds) Wren will wait for the swap partition (provided via the `wren-swap` option) to become available to the system before trying to enable it.

  Default value is **10**.
