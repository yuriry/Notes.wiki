# Environment variables

Edit ```~/Library/LaunchAgents/environment.plist```.  The file should look like this:

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>Label</key>
	<string>my.startup</string>
	<key>ProgramArguments</key>
	<array>
		<string>sh</string>
		<string>-c</string>
		<string>
                    launchctl setenv VARIABLE1 VALUE1
                    launchctl setenv VARIABLE2 VALUE2
                    launchctl setenv VARIABLE3 VALUE3
                    ...
                </string>
	</array>
	<key>RunAtLoad</key>
	<true/>
</dict>
</plist>
```
The environment variables set in ```environment.plist``` should be available on next login.  Alternatively, the following script can be used to load the variables:
```bash
launchctl unload ~/Library/LaunchAgents/environment.plist && \
launchctl load ~/Library/LaunchAgents/environment.plist && \
echo SUCCESS || launchctl error $?
```
# Merging partitions
[This post](https://apple.stackexchange.com/a/325322/311438) shows how to merge empty partitions with primary APFS partition.
Assuming we want to merge ```disk0s3```:
```bash
# Delete disk0s3 container
sudo diskutil apfs deleteContainer disk0s3
# Erase the volume
sudo diskutil eraseVolume "Free Space" %noformat% /dev/disk0s3
# Resize the main disk0s2 container
sudo diskutil apfs resizeContainer disk0s2 0
```
# Tweaking Bootcamp
[This is a very good post](https://fluentbytes.com/tweaks-after-setting-up-a-mac-book-pro-with-boot-camp-as-a-windows-machine), especially for switching scrolling direction (in admin mode):
```PowerShell
Get-ItemProperty HKLM:\SYSTEM\CurrentControlSet\Enum\HID\*\*\Device` Parameters FlipFlopWheel -EA 0 | ForEach-Object { Set-ItemProperty $_.PSPath FlipFlopWheel 1 }
```
# Writing to NTFS drive
Borrowed from [here](https://www.makeuseof.com/tag/write-ntfs-drives-el-capitan-free/).  I use it on Mojave 10.14.5.

Create or edit ```/etc/fstab```
```
LABEL=VOLUME_NAME none ntfs rw,auto,nobrowse
```
Where ```VOLUME_NAME``` is the volume name given to the NTFS disk during formatting.
The volume will appear in ```/Volumes``` folder.  You can add it to the Favorites sidebar for easy access and un-mounting.