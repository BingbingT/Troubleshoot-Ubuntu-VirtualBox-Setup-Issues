# Troubleshoot-Ubuntu-VirtualBox-Setup-Issues
VirtualBox can't find a bootable operating system

Follow these steps to avoid common boot errors when setting up Ubuntu in VirtualBox: 

1. Allocate Resources 

    Set Video Memory to at least 128 MB. 
    Enable 3D Acceleration (optional but recommended). 
    Assign at least 2 CPU cores. 
    Allocate 2–4 GB RAM (depending on your system). 

2. Fix Graphics Controller 

    Change Graphics Controller from VMSVGA → VBoxSVGA. 
    If issues persist, try VBoxVGA as a fallback. 

3. Disable Conflicting Windows Features 

    Turn off Hyper-V. 
    Disable Windows Virtual Machine Platform. 
    Disable Windows Hypervisor Platform. 
    Reboot your laptop after making these changes. 

4. Attach Ubuntu ISO 

    Go to Settings → Storage. 
    Under Controller: IDE, attach the Ubuntu ISO file. 
    Verify the ISO is valid (download fresh from Ubuntu’s official site). 

5. Fix Boot Order 

    Go to Settings → System → Motherboard. 
    Adjust Boot Order so Optical (CD/DVD) is listed before Hard Disk. 
    Save changes. 

6. Start the VM 

    Launch the VM. 
    Ubuntu should now boot into the installer. 
    Proceed with installation as normal. 

 
Result: 
By ensuring the ISO is mounted correctly and the boot order prioritizes the optical drive, Ubuntu installs successfully in VirtualBox. 

 
