Program Name:
ArchXyrif – Semi-Automated & Interactive 
Arch Linux Install Script

Aim of the Project:

ArchXyrif aims to provide a semi-automated, interactive, and guided installation experience for Arch Linux.
Instead of performing everything manually, ArchXyrif walks the user through each stage of the installation with prompts, menu selections, optional features, and error-handling.

It is designed to:

simplify the Arch installation process

remain fully transparent and interactive

offer both quick-install and advanced paths

support BIOS & UEFI, encryption, quick(simplified) & custom partitioning(manual), and system customization.

You can either use:
-Quick format/partition to:
Give selected drive size to root/home folder and select if swap is on or off. Then select from ext4 or btrfs filesystems.

-Custom format/partition path, select disk manually, create partitions manually, give them mountpoints manually and format the drive or multiple drives to ext4, btrfs, xfs or f2fs.

-Then there is a route for creating lv/Luks drives and give logical volumes mountpoints.

⚠️ Important Warning

This script formats and partitions disks, unmounts, removes disk layouts and encryptions before new installation.
Use with caution.

How to Use ArchXyrif
--------------------
1. loadkeys fi or en etc. depending your keyboard language/layout. 

2. Create a Bootable USB

3. Use Balena Etcher or another tool to flash the latest Arch Linux ISO on a USB drive:
https://archlinux.org/download/

4. Change your bootable device priority on USB, launch the Arch Linux Installation media. Make sure you are connecter to the internet.

How to use the actual installer after booting up:
-------------------------------------------
1.Install git:
Pacman -Sy git ->
2.Use git clone:
git clone https://GitHub.com/terra88/archxyrif
3.Open file directory:
-> cd archxyrif
4.Give user rights to the file:
-> chmod +x ./archxyrif-install.sh
5.Launch the installer:
-> ./archxyrif-install.sh
-------------------------------------------

Version History & Updates

Below is a chronological list summarizing each release.

🔹 Version 1.0

Basic disk selection and partitioning

Clears existing encryption

Auto-creates Boot/Root/Home/Swap

Auto swap calculation

fstab, mounting, mkinitcpio

GRUB installation (Secure Boot supported)

Base system pacstrap

User, locale, timezone setup

Optional extra packages and AUR installs

🔹 Version 1.3

Renamed installer script

Added mirror selection (USA, CA, DE, FI, UK, JP, AU, custom ISO code)

Added pacman helper (retry logic)

Safe install mode (file overwrite handling)

GPU driver selection

Window manager selection

Display manager selection

Revised extra pkg handling and AUR helper changed to Paru

🔹 Version 1.3.1

Improved user rights and keyboard layout for x11

New interactive headers

Added Hyprland theme installer (optional)

Added wallpapers + hyprlock setup

Hyprland keybinds documentation

🔹 Version 1.3.6

Interactive guidance during installation

Three new quick partition schemes:

ext4 root/home

btrfs root/home

btrfs root + ext4 home

Error handling for password mismatch

Improved chroot and mkinitcpio logic

🔹 Version 1.3.9

More disk layout options

One-disk or two-disk partitioning

Manual root/home sizing

EXT4 & BTRFS supported

Error-checked partition sizing

🔹 Version 1.4

Full code refactor into modular functions

UEFI + BIOS support

Clean menu + structured installation flow

Manual root/home sizing

EXT4 / BTRFS filesystem options

Combined or separated root/home layouts

Snapshot-ready btrfs configuration

🔹 Version 1.4.1

Custom partition + format mode

Fully manual raw partition creation

Filesystem options expanded (ext4, btrfs, xfs, f2fs, fat32, swap)

Mount points: /boot /root /home swap /data1 /data2

Swap optional

Multi-partition flexibility

🔹 Version 1.4.4

Custom partition + format now supports BIOS & UEFI

Multi-disk support (e.g., /boot on disk1, /data on disk2)

LUKS/LVM encryption path

Multi-disk LVM pools

Additional data mountpoints (/dataX)

🔹 Version 1.4.6

Bug fixes & tweaks

Fixed LVM size allocation (100%FREE)

New WM options: Niri, Cinnamon, Mate

Improved display manager auto-selection

Extra package installation for Hyprland + SDDM

More features coming soon (server profiles, etc.)

Version 1.5 - Release!!!

Did Major fixes to the archxyrif - automated install script. Everything has been tested twice on both Bios and Uefi machine, at the same time with 0 errors!!! And every install booted up on both sides, even the encrypted ones.

-Fixes:
Created virtual machines for both on UEFI and BIOS side, and ran through the Quick Partition, Custom Partition and LV/Luks Partition / Format paths, and made sure that they all work correctly, and that the script actually delivers what it promises.

-Had to do some major changes with, how the Grub installation works, so that Bios and UEFI support can both co-exist in the same script, but everything is installing correctly now.

-Changed how the quick_format partition and format works, and fixed a bug where /home was left unallocated if the user chose to select "Press enter to use remaining space as /home directory" without actually setting home partition size manually.

-Custom partition works as before, Everything is set manually, usermalfunction can always occur, but the script itself should work as intended.

-Luks and lv path both working for Bios and UEFI, without issues.

-So no more "Grub rescue" for Bios, no matter what path you choose to partition/format with and correct layout/functions for partition/format & creating GRUB.

-Other than that cleaned the script quite a bit. CHEERS!!!! Enjoy!!