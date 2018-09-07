# Android Studio
- Download [Android Studio](https://developer.android.com/studio/)
- Follow [installation instructions](https://developer.android.com/studio/install#linux)
- Configure [VM acceleration for Linux](https://developer.android.com/studio/run/emulator-acceleration?utm_source=android-studio#vm-linux) (Ubuntu [KVM installation instructions](https://help.ubuntu.com/community/KVM/Installation))
  - Install KVM-related packages<br/>
     ```sudo apt-get install qemu-kvm libvirt-bin```
  - Add libvirtd group<br/>
    ```sudo addgroup libvirtd```
  - Add yourself to libvirtd group<br/>
    ```sudo adduser `id -un` libvirtd```
  - Add yourselv to kvm group<br/>
    ```sudo adduser `id -un` kvm```
  - Re-login
  - Run<br/>
    ```emulator -check-accel```<br/>
    Output should be like this:
    ````
    accel:
    0
    KVM (version 12) is installed and usable.
    accel
    ````
# [Run apps on a hardware device](https://developer.android.com/studio/run/device)
Run ```sudo apt-get install android-tools-adb``` to configure default set of ```udev``` rules for all Android devices.


