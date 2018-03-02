# Disclaimer
These are my personal notes.  No guarantee is made that the instructions here will work for any other person.
# Windows recovery
Information on how to reset or reinstall Windows 10 on a Dell computer [can be found here](http://www.dell.com/support/article/ae/en/aedhs1/sln297920/reset-or-reinstall-windows-10-on-your-dell-computer?lang=en).
And [here is the link](http://www.dell.com/support/home/us/en/19/Drivers/OSISO/WT64A) to download recovery image for a Dell PC. It'll ask for the service tag and will offer a download link if the recovery image is available.
## Create bootable Windows 10 USB drive on Ubuntu
- Install winusb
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
1. Power off Dell XPS 9560 Dell Laptop
2. Insert USB drive
3. Power on Dell XPS 9560 Dell Laptop
4. Press F12 to get to the boot menu
5. Go to BIOS settings
6. In System Configuration -> SDATA Operation, restore **RAID On* option
7. Save and reboot
8. Press F12 to get to the boot menu
9. Boot from USB drive
10. Follow on-screen prompts until you get to **Choose an option** and choose **Troubleshoot**
11. Proceed as you wish. **WARNING: Some options here wipe out all data on your hard drive!**.  I've chosen **Recover from Drive** and then **Just remove my files**
