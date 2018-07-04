# Android Studio
- Download [Android Studio](https://developer.android.com/studio/)
- Follow [installation instructions](https://developer.android.com/studio/install#linux)
- Configure [VM acceleration for Linux](https://developer.android.com/studio/run/emulator-acceleration?utm_source=android-studio#vm-linux)
  - Install KVM-related packages<br/>
     ```sudo apt-get install qemu-kvm libvirt-bin```
  - Add libvirtd group<br/>
    ```sudo addgroup libvirtd```
  - Add yourself to libvirtd group<br/>
    ```sudo adduser `id -un` libvirtd```

Ubuntu [KVM installation instructions](https://help.ubuntu.com/community/KVM/Installation)