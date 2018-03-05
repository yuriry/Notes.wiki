# Disclaimer
These are my personal notes.  No guarantees are made that the instructions here will work for any other person.
# Windows recovery
Information on how to reset or reinstall Windows 10 on a Dell computer [can be found here](http://www.dell.com/support/article/ae/en/aedhs1/sln297920/reset-or-reinstall-windows-10-on-your-dell-computer?lang=en).
And [here is the link](http://www.dell.com/support/home/us/en/19/Drivers/OSISO/WT64A) to download recovery image for a Dell PC. It'll ask for the service tag and will offer a download link if the recovery image is available.
## Create bootable Windows 10 USB drive on Ubuntu
- Install **woeusb**
```
sudo add-apt-repository ppa:nilarimogard/webupd8 
sudo apt-get update  
sudo apt-get install woeusb 
```
- Plug in USB drive.  On my system, the device name is `/dev/sda`.
- Unmount currently mounted partitions on USB drive.  In my case, the following was enough.
```
umount /dev/sda1
```
- Create bootable USB. **WARNING: this wipes out all data on USB drive!**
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