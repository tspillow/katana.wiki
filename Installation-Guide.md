# Preamble
New here? Welcome to Katana Linux.

Katana Linux is a optimized, imperative-declarative distro based on Arch Linux.

### Features:

- flexible
- customizable, like arch
- declarative system coded in Lua ([kissaki](https://github.com/tspillow/kissaki))
- dynamic performance management and improved latency with `ananicy-cpp`

# Installation
##### Katana uses a gentoo-style installation system (stage3 tarballs), that in the next releases will come with many flavors.

#### You can grab a live ISO of any distro you like (eg: Arch, Mint, Fedora), and download [this](https://github.com/tspillow/katana/releases/download/1.0/katanalinux-v1.0-rootfs-tty.tar.xz)

#### Then create a directory called `/mnt/katana`:
```bash
sudo mkdir -p /mnt/katana
```

#### Mount the drive you want to install. You can identify yours with `lsblk`:
```
lsblk
```

- `sda`, `sdb`, `sdc`, ... - sata drive
- `nvme0n1`, `nvme0n2`, ... - nvme drive

#### In NVMe drives, partitions are identified with `p`:
- `nvme0n1p1` - partition 1, equivalent to `sda1`
- `nvme0n1p2` - partition 2, equivalent to `sda2`

#### Before mounting, completely format and wipe your drive:
- UEFI:
```bash
mkfs.vfat -F 32 /dev/yourdrivesbootpartition
mkfs.ext4 /dev/yourdrivesrootpartition
```
- BIOS:
```bash
mkfs.ext4 /dev/yourdrivesrootpartition
```
#### Now, mount the drive:
- UEFI:
```bash
mount /dev/yourdrivesrootpartition /mnt/katana
mount --mkdir /dev/yourdrivesbootpartition /mnt/katana/boot/efi
```
- BIOS:
```bash
mount /dev/yourdrivesrootpartition /mnt/katana
```
#### To format your disk, it's recommended to use `cfdisk`:
```bash
cfdisk /dev/yourtargetdisk
```
- UEFI:
Choose GPT in the first menu.

<h4 align="center"> And make a layout like this: </h4>

<div align="center">

<img width="916" height="216" alt="image" src="https://github.com/user-attachments/assets/c3e5346d-a707-42f4-a09f-a05d79e3f16d" />

</div>
- BIOS
Choose MBR in the first menu.
If you want GPT in BIOS, continue reading.

-- MBR

- '/dev/sda1': Type: `Linux (0x83)`, Size: `512MB-1GB` MARK AS BOOTABLE!!!!!!!
- '/dev/sda2': Type: `Linux (0x83)`, Size: `rest of the disk`

-- GPT

- '/dev/sda1`: Type: `BIOS Boot` or `BIOS grub`, Size: `1MB-2MB`
- '/dev/sda2`: Type: `Linux root (x86_64), Size: `rest of the disk`

#### Extract the `.tar.xz` file we got before:
```bash
cd Downloads
sudo tar xvf katanalinux-v1.0-rootfs-tty.tar.xz -C /mnt/katana
```

#### Finally, install `grub` and generate a config.
- UEFI
```bash
sudo grub-install /dev/sda1 --target=x86_64-efi
sudo grub-mkconfig -o /boot/grub/grub.cfg
```

If /boot/grub isn't found:
```bash
sudo grub-mkconfig -o /boot/grub2/grub.cfg
```

If `grub-mkconfig` doesn't exist:
```bash
sudo grub2-mkconfig -o /boot/grub/grub.cfg
```
- BIOS
```bash
sudo grub-install --targer=i386-pc /dev/yourdrive
```

If /boot/grub isn't found:
```bash
sudo grub-mkconfig -o /boot/grub2/grub.cfg
```

If `grub-mkconfig` doesn't exist:
```bash
sudo grub2-mkconfig -o /boot/grub/grub.cfg
```

And reboot.

# Post Installation
Well, this seems stupid to say, but make sure you are in Katana Linux
in the first place.

```bash
cat /etc/os-release | grep -E '^NAME=|^VERSION='
```

If you see `Katana Linux` and `1.0`..

CONGRATS! Welcome again to Katana Linux!

```bash
sudo kissaki reset-config
sudo kissaki rebuild
sudo kissaki config
```

And edit the config. When you are comfy with your changes:

```bash
sudo kissaki rebuild
```

Install a desktop environment of your choice.
Since Katana is built on Arch Linux, anyone who uses Arch will learn Katana easily.