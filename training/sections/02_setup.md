# Setup

Linux setup involves several key components:

- **Kernel** # Core of the OS, manages hardware and system resources.
- **Boot Process** # Sequence of steps to start the OS.
- **Service Management** # Managing background services and daemons.
- **File System** # Organization and structure of files and directories.
  - Hierarchy

## Boot Process

- **BIOS/UEFI** — Initial hardware checks and bootloader loading.
- **Master Boot Record (MBR)/GUID Partition Table (GPT)** — 
  - First sector of Hard Disk.
  - The size of the MBR is just 512 bytes.
  - Contains bootloader code and partition table on 
- **Bootloader (GRUB)** — Loads the Linux kernel and initial RAM disk.
- **Kernel Initialization** — Kernel sets up hardware and mounts root filesystem.
- **Initial RAM Disk (initrd/initramfs)** — Temporary root filesystem for kernel modules.
- **init/systemd** — First user-space process, manages services and system initialization.

Boot process can be automated using the following tools:

- Kickstart 
- AutoYaST

### Rebooting

- `sudo shutdown -h 10:00 "Shutting down for scheduled maintenance."` — Schedule system shutdown at 10:00
- `halt` — Shutdown system
- `poweroff` — Power off system
- `reboot` — Reboot system

## Service Management

Reliance on Systemd for service management:
- Parallel startup of services
- On-demand starting of daemons
- Use of units to manage resources

Commands for managing services with systemd:

- `sudo systemctl enable httpd` — Enable httpd (Apache) service to start at boot
- `sudo systemctl disable httpd` — Disable httpd (Apache) service from starting at boot
- `sudo systemctl restart httpd` — Restart the httpd (Apache) service
- `sudo systemctl reload httpd` — Reload the httpd (Apache
- `sudo systemctl status httpd` — Show status of the httpd (Apache) service
- `sudo systemctl start httpd` — Start the httpd (Apache) service
- `sudo systemctl stop httpd` — Stop the httpd (Apache) service

## Filesystem

Terms:

- **Partition** /dev/sda1
- **Filesystem Type** EXT3/EXT4/XFS/BTRFS...
- **Mounting parameters** MountPoint
- **Base Folder** (where OS is stored) /

Hierarchy:

- `/` — Root directory
- `/bin` — Essential command binaries
- `/sbin` — System binaries
- `/boot` — Boot loader files
- `/etc` — System configuration files, global
- `/lib` — Shared libraries
- `/opt` — Optional application software packages
- `/proc` — Process and kernel information virtual filesystem
- `/root` — Home directory for the root user
- `/srv` — Data for services provided by the system
- `/tmp` — Temporary files
- `/usr` — User utilities and applications
  - `/usr/bin, /usr/local/bin and /usr/local/sbin` — User specific utilities and applications
- `/var` — Variable data files
- `/dev` — Device files
- `/media` — Removable media mount points
- `/mnt` — Temporary mount points
- `/home` — User home directories

