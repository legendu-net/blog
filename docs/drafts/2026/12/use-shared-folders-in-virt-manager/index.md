---
title: Use Shared Folders in Virt-Manager
created: '2026-12-09T02:03:17.180338-08:00'
date: '2026-12-09T02:03:17.180346-08:00'
authors:
  - bendu
label: use-shared-folders-in-virt-manager
license: CC-BY-4.0
tags:
  - computer science
  - programming
  - VM
  - KVM
  - QEMU
  - Virtual Machine Manager
  - virt-manager
  - VirtIO-FS
  - shared
  - folder
  - Linux
  - Windows
---

**Things on this page are fragmentary and immature notes/thoughts of the author. Please read with your own judgement!**

Sharing files between a host machine and virtual machines running in Virt-Manager
can be done efficiently with **VirtIO-FS**,
a shared file system designed for fast host-guest data exchange.
This guide covers configuring VirtIO-FS shared folders in Virt-Manager
for both Linux and Windows guests.

## Host Configuration

Before configuring the guest operating system,
power off the virtual machine and set up the shared folder on the host machine in Virt-Manager.
This process is identical for both Linux and Windows guests.

1. **Enable Shared Memory**:
   Open the virtual machine's details in Virt-Manager and navigate to the **Memory** tab.
   Check **Enable shared memory** (this is a prerequisite for VirtIO-FS).

1. **Add Filesystem Hardware**:
   Click **Add Hardware** and select **Filesystem**.

1. **Configure the Shared Folder**:

   - **Driver**: Select `virtiofs`.
   - **Source Path**: Browse to and select the folder on your host machine to share with the VM.
   - **Target Path**: Assign a mount tag to the shared folder (for example, `host_share`).
     This tag is used within the guest OS to identify and mount the shared directory.

<img width="1278" height="898" alt="Virt-Manager VirtIO-FS shared folder configuration" src="https://github.com/user-attachments/assets/f31ad2a1-cbe0-4747-a8ba-2a975aae3169" />

## Linux Guest Configuration

Once the host is configured, follow these steps inside your Linux guest to access the shared folder:

1. **Create a Mount Point**:
   Open a terminal and create a directory where the shared folder will be mounted:

   ```bash
   sudo mkdir -p /mnt/shared
   ```

1. **Mount the Shared Folder**:
   Use `mount` with filesystem type `virtiofs` and the mount tag defined in Virt-Manager
   (replacing `host_share` and `/mnt/shared` with your own tag and mount point if different):

   ```bash
   sudo mount -t virtiofs host_share /mnt/shared
   ```

1. **Permanent Mounting (Optional)**:
   To mount the shared folder automatically at boot, add an entry to `/etc/fstab`
   (including `nofail` prevents the guest from hanging at boot if the share is unavailable):

   ```text
   host_share /mnt/shared virtiofs defaults,nofail 0 0
   ```

## Windows Guest Configuration

Setting up a VirtIO-FS shared folder in a Windows guest requires installing WinFSP,
the VirtIO-FS driver, and enabling the VirtIO-FS service.

1. **Install WinFSP (Windows File System Proxy)**:
   Download and install the latest version of WinFSP from its official website.
   WinFSP provides the FUSE (Filesystem in Userspace) layer required by VirtIO-FS on Windows.

1. **Install VirtIO-FS Drivers**:

   - Download `virtio-win.iso` (for example, from the Fedora Project's VirtIO driver releases).
   - Attach `virtio-win.iso` to your Windows VM as a virtual CD/DVD drive in Virt-Manager.
   - Open **Device Manager** in the Windows guest, locate the unknown **Mass Storage Controller**
     (or similar device with a yellow exclamation mark), right-click it, and select **Update driver**.
   - Choose **Browse my computer for drivers**, point to the attached `virtio-win` CD/DVD drive,
     and ensure **Include subfolders** is checked to install the VirtIO-FS driver.

1. **Start the VirtIO-FS Service**:

   - Open the **Services** application in Windows and locate **VirtIO-FS Service**.
     (If the service does not appear after installing the driver via Device Manager,
     run `virtio-win-guest-tools.exe` from the `virtio-win` ISO.)
   - Right-click the service and select **Start**.
   - To start it automatically on every boot, open **Properties** and set **Startup type** to **Automatic**.

Once the service is running, the shared folder should appear as a new drive in File Explorer
(typically `Z:`).

## Troubleshooting Tips

- **SELinux Permissions (Linux Hosts)**:
  If your Linux host has SELinux enabled and you encounter permission errors,
  adjust the SELinux context on the host shared directory so the VM can access it
  (for example, `sudo semanage fcontext -a -t virt_image_t "/path/to/share(/.*)?" && sudo restorecon -Rv /path/to/share`).
- **Driver and Service Checks (Windows Guests)**:
  Verify that both WinFSP and the VirtIO-FS driver from `virtio-win.iso` are installed,
  and confirm that **VirtIO-FS Service** is running in **Services**.
- **Samba as an Alternative**:
  If you encounter persistent issues with VirtIO-FS,
  sharing a folder over Samba from the host and mounting it as a network drive in the guest
  is a reliable alternative.

## References

- [](#run-virtual-machines-on-linux)
- [](#use-shared-folders-in-virtualbox)
