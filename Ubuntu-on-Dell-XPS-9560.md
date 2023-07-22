# Disclaimer
These are my personal notes.  No guarantees are made that the instructions here will work for any other person.
# Introduction
When I first got this laptop, I deleted Windows 10 and installed Ubuntu as a single OS on the laptop.  Then I wanted to go back to a dual-boot laptop with Windows 10 and Ubuntu.  This is why this guide starts with Windows recovery.
# Windows recovery
Information on how to reset or reinstall Windows 10 on a Dell computer [can be found here](http://www.dell.com/support/article/ae/en/aedhs1/sln297920/reset-or-reinstall-windows-10-on-your-dell-computer?lang=en).
And [here is the link](http://www.dell.com/support/home/us/en/19/Drivers/OSISO/WT64A) to download recovery image for a Dell PC. It'll ask for the service tag and will offer a download link if the recovery image is available.
## Create bootable Windows 10 USB drive on Ubuntu
1. Install **woeusb**
```
sudo add-apt-repository ppa:nilarimogard/webupd8 
sudo apt-get update  
sudo apt-get install woeusb 
```
2. Plug in USB drive.  On my system, the device name is `/dev/sda`.
3. Unmount currently mounted partitions on USB drive.  In my case, the following was enough.
```
umount /dev/sda1
```
4. Create bootable USB. **WARNING: this wipes out all data on USB drive!**
```
sudo woeusb --device ~/Downloads/Windows10.iso /dev/sda
```
## Restore RAID On settings and recover Windows 10 to factory state
1. Power off Dell XPS 9560 Laptop
2. Insert USB drive
3. Power on Dell XPS 9560 Laptop
4. Press F12 to get to the boot menu
5. Go to BIOS settings
6. In System Configuration -> SDATA Operation, restore `RAID On` option
7. Save and reboot
8. Press F12 to get to the boot menu
9. Boot from USB drive
10. Follow on-screen prompts until you get to `Choose an option` and choose `Troubleshoot`
11. Proceed as you wish. **WARNING: Some options here wipe out all data on your hard drive!**.  I've chosen `Recover from Drive` and then `Just remove my files`.
12. After installation and reboot the system asked me to allow (`F12`) or to not allow (`ESC`) clearing TMP keys. I allowed, the system re-booted and Windows 10 was configured to the factory state.
## Install network drivers and run Windows Update
After Windows 10 was configured to the factory state, WiFi was disabled. Go to [this page](http://www.dell.com/support/home/us/en/19/product-support/product/xps-15-9560-laptop/drivers) on a different computer, search for `WiFi` and download `Killer Wireless 1435 1535 WiFi Driver`.  Copy the downloaded executable to Dell XPS 9560 Laptop through a USB drive and install the driver.  Now the laptop can be connected to network and updated.
## Windows 10 Fall Creators Update 1709
This update took over two days to finish.  After numerous failures and system reboots, a link *Windows 10 Update Assistant* appeared on my desktop. Clicking this link and following on screen instructions is the key to finishing this update.  Just search *Windows 10 Fall Creators Update 1709 stuck* to see how painful this update is.

After installing Windows 10 Fall Creators Update 1709, go to Settings -> Windows Update to install more updates.
## Create a recovery drive
The instructions on how to create recovery drive are available on [Microsoft support site](https://support.microsoft.com/en-us/help/4026852/windows-create-a-recovery-drive).  This is worth doing in case we need to recover to the latest Windows version.

# Ubuntu Installation
## Change SATA Operation to AHCI
1. In Windows 10, type **Change advanced Startup Options** in Start menu, then **Restart Now** -> **Troubleshoot** -> **Advanced Options** -> **Startup Settings** -> **Restart**
2. Press **F12** during restart, choose BIOS Setup from the menu on the screen.
3. Go to **Settings** -> **System Configuration** -> **SATA Operation** and change SATA Operation from **RAID On** to **AHCI**.
4. Read the message in the **Warning** dialog, and if you agree, press **Yes**.
5. Press **Apply** and **Exit**.
6. Laptop reboots and shows boot options enabled in step **1**.
7. Choose **4 Enable Safe Mode**
8. In **Control Panel** -> **Device Manager** check that the **IDE ATA/ATAPI controller** is **Intel(R) 100 Series/C230 Chipset Family SATA AHCI Controller**.  This will allow rebooting normally to Windows 10.
9. Reboot normally to Windows 10.
10. If you reboot again, **F12** -> **BIOS Setup** -> **SATA Operation**, SATA Operation should be **AHCI**.

## Shrink Windows 10 partition
1. Shutdown the laptop, insert bootable Ubuntu flash drive prepared earlier.
2. Power on, press **F12** during startup, boot using the flash drive.
3. Choose **Try Ubuntu without installing**, press **e**, and at the end of the ```linux``` line add ```nouveau.modeset=0```, then press **Ctl+X** or **F10** to boot Ubuntu.
4. Launch GParted.  Select main partition occupied by Windows 10, resize it to the desired size.  In my case it was 128 GB.  Apply pending operations.
5. Reboot Windows 10 [at least twice](https://gparted.org/faq.php#faq-7).  After the first reboot, in my case, the File Manager still showed the original disk size, but after the second reboot it showed correct size of 128 GB.

## Install Ubuntu
1. Shutdown the laptop, insert bootable Ubuntu flash drive prepared earlier.
2. Power on, press **F12** during startup, boot using the flash drive.
3. Choose **Try Ubuntu without installing**, press **e**, and at the end of the ```linux``` line add ```nouveau.modeset=0```, then press **Ctl+X** or **F10** to boot Ubuntu.  (Editing ```linux``` does not seem necessary for Ubuntu 18.04)
4. If you are installing Ubuntu 18.04, apply [this workaround](https://bugs.launchpad.net/ubuntu/+source/ubiquity/+bug/1751252/comments/14) before launching the installer. 
 Click **Install Ubuntu 17.10** (or 18.04) icon on the desktop.
5. Select Language, connect to WiFi
6. Select **Install third-party software for graphic and Wi-Fi hardware, Flash, MP3 and other media**, check **Turn off Secure Boot** and enter a password that will be required later.
7. If you shrank Windows 10 partition as described earlier, **Installation type** screen will offer **Install Ubuntu alongside Windows Boot Manager**.  Choose this option and click **Install Now**.
8. Click **Continue** in **Write the changes to disks?** dialog.
9. Finish [the remaining steps](https://tutorials.ubuntu.com/tutorial/tutorial-install-ubuntu-desktop#0) of the installation wizard.
10. After finishing installation, the installation wizard will ask to reboot the laptop.  After rebooting, the system will present the boot menu with various login options.
## Optional steps
### Ubuntu 17.10 freezes during boot
If your laptop freezes when starting Ubuntu, you may need to set ```nouveau.modeset=0``` at the end of ```linux``` line in the boot menu as described earlier.  After booting Ubuntu, you may want to add ```nouveau.modeset=0``` option to /etc/default/grub:
```
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash nouveau.modeset=0"
``` 
```sudo update-grub``` will re-generate the grub boot menu using new settings.

### Ubuntu 18.04 freezes after entering password at login screen
Apply [this workaround](https://askubuntu.com/a/1029896) to install ```nvidia-390```

### Update software
Run **Software Updater** to install the latest updates

### Chrome browser
Install [Chrome browser](https://www.google.com/chrome/)

### nVidia video driver
Install nVidia video driver
```
sudo apt-get install nvidia-390
```
The installation process will ask you to disable **Secure Boot** option.
After installing nvidia-352 the ```nouveau.modeset=0``` option can be removed from the grub configuration.

Personally I use nouveau video driver because Gnome desktop constantly crashes with nVidia driver and the screen is flickering a lot during system boot.  To uninstall nVidia driver, run:
```
sudo apt-get remove --purge nvidia-*
sudo apt-get install ubuntu-desktop
sudo rm /etc/X11/xorg.conf
```
Do not forget to restore ```nouveau.modeset=0``` option.

### Font size in the grub boot menu
If text in your grub boot menu is too small, follow [this post](https://askubuntu.com/a/142332). In my case I simply set ```GRUB_GFXMODE=1024x768``` in ```/etc/default/grub``` and ran ```sudo update-grub```.

### Google Drive access
After investigating various options I chose [overGrive](https://www.thefanclub.co.za/overgrive) as the closest approximation of Google Drive version for Mac.

# Restoring grub from live USB
Please see [Disclaimer](#disclaimer) before following my personal notes.

Out of the blue my dual-boot Dell XPS 9560 stopped offering grub menu.  `boot-repair` failed for me with `Locked-NVram detected` error message, but the steps below worked.  My laptop boots in UEFI mode with secure boot unlocked.

1. List partitions
```bash
sudo fdiks -l
```
Note Ubuntu and EFI partitions.  In my case they were `/dev/nvme0n1p6` and `/dev/nvme0n1p2` respectively.

2. Mount partitions
```bash
sudo mount /dev/nvme0n1p6 /mnt
sudo mount /dev/nvme0n1p2 /mnt/boot/efi
```

3. Restore grub
```bash
sudo grub-install --boot-directory=/mnt/boot /dev/nvme0n1
```

4. Un-mount partitions
```bash
sudo umount /mnt/boot/efi
sudo umount /mnt
```
5. Reboot the system

# Restoring GRUB from Live USB (2nd edition)
## Boot Repair
```bash
sudo add-apt-repository ppa:yannubuntu/boot-repair
sudo apt update
sudo apt install boot-repair
```

## grub-install
```bash
mkdir /mnt/os
mkdir /mnt/efi
sudo fdisk -l
# replace nvme0n1* below with your device names for Linux and EFI partitions
sudo mount /dev/nvme0n1p5 /mnt/os
sudo mount /dev/nvme0n1p2 /mnt/efi
sudo grub-install --boot-directory /mnt/os/boot --efi-directory /mnt/efi /dev/nvme0n1
```

## Force to boot to Ubuntu
This command is displayed in `boot-repair` dialog that it shows at the end.
From admin command prompt in Windows:
```cmd
bcdedit /set {bootmgr} path EFI\ubuntu\shimx64.efi
```
Before running `bcdedit`, make verify the location of the ubuntu `*.efi` file.

[UbuntuBR]:https://help.ubuntu.com/community/Boot-Repair
[BR]:https://sourceforge.net/p/boot-repair/home/Home/
