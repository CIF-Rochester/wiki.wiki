Unfortunately, Virtual Machine Manager does not have simple buttons to do this so open terminal.

# Find the Current Virtual Disk Path
1. Open Virtual Machine Manager
2. Open your VM
3. Open the VM Details menu (the light bulb icon)
4. Navigate to the VirtIO Disk <#> tab.
5. Find the source path value. This is the path of the virtual disk. Write this somewhere.

![image](https://github.com/user-attachments/assets/d2bb063d-7c7c-4262-ae2e-5e1dc2c32138)

# Increase disk size
You'll need root access to do this.
1. Run `sudo cd <insert directory here>`
2. Run `sudo qemu-img create -f qcow2 -o preallocation=metadata <NEW_DISK_NAME>.qcow2 <GIGABYTES>G`
3. Run `sudo virt-resize --expand /dev/sda2 <NEW_DISK_NAME>.qcow2 <OLD_DISK_NAME>.qcow2`
The new disk file will now have the exact contents of the old file with a different size.

# Recreate the VM's Disk
1. Make sure the VM is off.
2. Open the VM Details menu again.
3. Click add hardware (bottom left of menu)
4. You'll be put into the Storage menu by default, this is what you want.
5. Put the path of the new .qcow2 file you generated.
6. Make sure the device type and bus type matches that of the old disk. 
7. Finish.

![image](https://github.com/user-attachments/assets/bf6e2733-a691-44cf-88c0-178239cae540)

# Remove the old disk.
1. Select the old disk in the details menu.
2. Click the remove button. This will not delete the original .qcow2 file.
3. Start the VM, make sure it is working fine.
4. Delete the original .qcow2 file to open up space.


