# Installation Guide

This guide details how to install HxS on an x86_64 UEFI machine.

The Live Installer Image is based on HxS GNU, extended with the `efi` subset.

## 1. Configure the Live System

### 1.1 Network Configuration

**Programs & Packages**:

- `ip(8)` from `iproute2`
- `ping(1)` from `inetutils`
- `dhcpcd(8)` from `dhcpcd`

The HxS Live System assumes an active internet connection; currently Wi-Fi is not supported.

> [!TIP]
> The live system automatically runs a `dhcpcd(8)` instance, if your network does not use DHCP, `/etc/resolv.conf` must be created manually.
>
> The `/etc/resolv.conf` file lists DNS servers used to resolve domain names. The following command sets `1.1.1.1` as the default nameserver, with `8.8.8.8` as a fallback:
>
> ```sh
> echo "nameserver 1.1.1.1" >/etc/resolv.conf
> echo "nameserver 8.8.8.8" >>/etc/resolv.conf
> ```

Finally, use `ping(1)` to test the network connection.

```sh
ping -c 3 main.hxs.juanvel400.com
```

### 1.2 XPT

**Programs & Packages**:

- `xpt(8)` from `xpt`

Synchronize the `xpt(8)` package database:

```sh
xpt -s
```

The live system comes with a featureful set of packages expected to cover most systems, if a package is missing, use `xpt(8)` to install it:

```sh
xpt -in PACKAGE
```

> [!NOTE]
> `xpt(8)` only accepts one package for each call, which means that to install multiple packages, one must run `xpt -in` individually for each package.

## 2. Partitioning

**Programs & Packages**:

- `lsblk(8)`, `mount(8)` and `cfdisk(8)` from `util-linux`
- `mkfs.ext4(8)` from `e2fsprogs`
- `mkfs.fat(8)` from `dosfstools`
- `mkfhs(1)` from `xpt`

Use `lsblk(8)` to list block devices (disks and partitions):

```sh
lsblk
```

> The guide assumes `/dev/sda` as the target disk

Use `cfdisk(8)` to create a partition scheme for the system.

> [!TIP]
> The following example serves as a reference partition scheme for most HxS systems
>
> | Partition   | Size                                          | Type                   | Filesystem | Mountpoint  |
> | ----------- | --------------------------------------------- | ---------------------- | ---------- | ----------- |
> | `/dev/sda1` | `512MiB` to `1GiB`                            | `EFI System Partition` | `FAT32`    | `/boot/efi` |
> | `/dev/sda2` | At least `1GiB`, preferably more than `10GiB` | `Linux root (x86_64)`  | `ext4`     | `/`         |
> | `/dev/sda3` | Usually `2GiB`                                | `Linux swap`           | `swap`     | `<none>`    |
>
> UEFI systems usually use `GPT` (GUID Partition Table). Ensure the disk's partition table is set to `GPT`

> [!WARNING]
> Utilities such as `mkfs.ext4(8)` or `mkfs.fat(8)` wipe entire partitions. Make sure the partition is safe to erase.

Format the root partition using `mkfs.ext4(8)`:

```sh
mkfs.ext4 /dev/sda2
```

> [!NOTE]
> On a fresh disk, format the `ESP`. If the disk has other Operating Systems, skip this.
>
> To format the `ESP`, use `mkfs.fat(8)`:
>
> ```sh
> mkfs.fat -F 32 /dev/sda1
> ```

Mount root on `/mnt` using `mount(8)`:

```sh
mount /dev/sda2 /mnt
```

Create the base system structure using `mkfhs(1)`:

```sh
mkfhs /mnt
```

Then, mount the `ESP` using `mount(8)`:

```sh
mount --mkdir /dev/sda1 /mnt/boot/efi
```

### 2.1 The Swap Partition

**Programs & Packages**:

- `fallocate(1)`, `mkswap(8)` and `swapon(8)` from `util-linux`
- `chmod(1)` from the `system:coreutils` provider (`sbase`, `coreutils`, `pxbase`)

Most systems may benefit from a swap partition, used to extend physical RAM by moving inactive memory pages to it.

To format a partition as `swap` using `mkswap(8)`:

```sh
mkswap /dev/sda3
```

Alternatively, a file can be created and used as a swap partition without repartitioning the disk.

Allocate `2GiB` to `/usr/swap0` with `fallocate(1)`, set the permissions to `rw-------` with `chmod(1)` and format it as `swap` with `mkswap(8)`:

```sh
fallocate -l 2GiB /mnt/usr/swap0
chmod 600 /mnt/usr/swap0
mkswap /mnt/usr/swap0
```

To enable swap using `swapon(8)`:

```sh
swapon /dev/sda3 # or /mnt/usr/swap0
```

## 3. Bootstrapping HxS

### 3.1 Choosing a set

HxS provides several sets, predefined collections of packages that compose a base system, each suited to different use cases.

#### 3.1.1 The Standard Set (`standard`)

This set provides first-class HxS packages, including `pxbase`, a core user utilities implementation, and `adam`, a sysvinit-compatible init system.

This set is experimental, as the projects it depends on are early and prone to breaking.

#### 3.1.2 The GNU Set (`gnu`)

This set is built on battle-tested GNU packages, including `coreutils`, the GNU file, text, and shell utilities, and `bash`, the GNU Bourne-Again Shell.

This set is preferred for setups that require stability, compatibility, or prefer a complete, assembled system.

#### 3.1.3 The Suckless Set (`suckless`)

> [!NOTE]
> This set, as well as the `suckless-minimal` set, have been deprecated in HxS release `26a4`, only `26a3` and `26a2` support this set.

This set uses packages from the [`suckless`](https://suckless.org/) Project, which strives for quality and minimalism. The packages include: `sbase`, a collection of portable unix tools, `sinit`, a suckless init, and `ubase`, a collection of unportable tools (alternative to `util-linux`).

> HxS does not provide `/etc/rc.init`, `/etc/rc.poweroff`, or `/etc/rc.reboot`. The user is expected to provide those.

#### 3.1.4 The Minimal Set (`minimal`)

The Minimal Set is a trimmed-down version of [Standard](./installation.md#311-the-standard-set-standard), using statically-linked builds of `pxbase`, `adam`, and `xpt`, and featuring a reduced base package set.

This set is designed for minimal containers, embedded systems, or rescue environments where size is a major priority.

#### 3.1.5 The Suckless-Minimal Set (`suckless-minimal`)

This set is a trimmed-down version of the [Suckless](./installation.md#313-the-suckless-set-suckless) Set. Similarly to the [Minimal](./installation.md#314-the-minimal-set-minimal) Set, the Suckless-Minimal set uses statically-linked builds of `sbase`, `ubase`, `sinit`, and `xpt`.

### 3.2 Subsets

Unlike sets, subsets are designed to expand a base installation by providing packages that complement a specific feature or necessity.

#### 3.2.1 `efi`

The `efi` subset includes packages to boot or administer UEFI-based systems.

Packages included by this subset are: `popt`, `efivar`, `efibootmgr`, and `grub-efi`.

### 3.3 Using `hxsbootstrap(1)` to Bootstrap a Base System

**Programs & Packages**:

- `hxsbootstrap(1)` from `hxsbootstrap`

Use `hxsbootstrap(1)` to bootstrap a base system:

```sh
hxsbootstrap \
    -x \
    -d /mnt \
    -s standard \
    -S efi \
    -v living
```

**Flags**

- `-x`: Use the system `xpt(8)` instead of bootstrapping `xpt.static`
- `-d /mnt`: Bootstrap HxS on `/mnt`
- `-s standard`: Use the `standard` set
- `-S efi`: Install the `efi` subset
- `-v living`: Use the `living` channel

> [!IMPORTANT]
> View [HxS Version](./version.md) to pick the version best suited to your system.

## 4. Configuring the Base System

### 4.1 Entering the Base System

**Programs & Packages**:

- `ecw(8)` from `xpt`
- `cp(1)`, `chroot(1)` from the `system:coreutils` provider (`coreutils`, `sbase`, `pxbase`)

First, copy the `/etc/resolv.conf` file from the live system using `cp(1)`:

```sh
cp /etc/resolv.conf /mnt/etc/resolv.conf
```

After bootstrapping, all the system configuration must be made inside a chroot.

The `ecw(8)` program provides a wrapper around `chroot(1)`:

```sh
ecw /mnt
```

### 4.2 Configuring the Shell

**Programs & Packages**:

- `bash(1)` from `bash`
- `dash(1)` from `dash`
- `mksh(1)` from `mksh`
- `chsh(1)` from `util-linux`
- `ln(1)` from the `system:coreutils` provider (`coreutils`, `sbase`, `pxbase`)

> [!NOTE]
> The following is a table of shells used by each set, configure the following commands according to the shell in use.
>
> | set                | shell     | package       |
> | ------------------ | --------- | ------------- |
> | `standard`         | `dash(1)` | `dash`        |
> | `minimal`          | `dash(1)` | `dash.static` |
> | `suckless-minimal` | `dash(1)` | `dash.static` |
> | `suckless`         | `mksh(1)` | `mksh`        |
> | `gnu`              | `bash(1)` | `bash`        |
>
> The `shush`, `shush.static`, and `zsh` packages provide alternative shells.

For compatibility with most scripts, symlink the installed shell to `/bin/sh` using `ln(1)`:

```sh
ln -sf dash /bin/sh
```

Set the `root` user's shell using `chsh(1)`:

```sh
chsh -s /bin/dash root
```

### 4.3 The Package Manager

**Programs & Packages**:

- `xpt(8)` from `xpt`

> [!IMPORTANT]
> Minimal sets ship with a static version of the `xpt` package, this is a trimmed-down version of `xpt` that lacks the networking subsystem entirely. Minimal sets can skip this section.
>
> The complete version of `xpt` depends on: `libarchive`, `openssl`, `zstd`, `zlib`, `xz`, `bzip2`, `sqlite3`, and `musl`.
>
> To install `xpt` in almost any HxS system, write the main repository to `/etc/xpt.d/index`, then exit the chroot, as outlined in [6. Reboot](./installation.md#6-reboot). Then, use the following commands to refresh the package database, uninstall `xpt.static`, and install `xpt`:
>
> ```sh
> xpt -d /mnt -s
> xpt -d /mnt -rp xpt.static
> xpt -d /mnt -in xpt
> ```
>
> Then, return to the chroot using `ecw(8)` as outlined in [4.1 Entering the Base System](./installation.md#41-entering-the-base-system)

The newly installed system does not provide any repositories, nor does it have a configured `xpt(8)`.

Write the `living` main repository in `/etc/xpt.d/index`:

```sh
echo "https://main.hxs.juanvel400.com/archive/living/x86_64" >/etc/xpt.d/index
```

> [!IMPORTANT]
> Ensure the release repository being written matches the release used during [3.3 Using `hxsbootstrap(1)`](./installation.md#33-using-hxsbootstrap1-to-bootstrap-a-base-system)

> [!TIP]
> Other main repositories are available, as shown in [Post-Install Recommendations # 2. The HxS Binary Repositories ](./post-install.md#2-the-hxs-binary-repositories).

Synchronize the `xpt(8)` Package Database:

```sh
xpt -s
```

### 4.4 Users

**Programs & Packages**:

- `passwd(8)` and `useradd(8)` from `shadow`

First, set the `root` user password using `passwd(8)`:

```sh
passwd root
```

Using the `root` user by default is insecure. Create a regular user for most use cases using `useradd(8)`:

```sh
useradd -m johndoe
```

Assign it a password using `passwd(8)`:

```sh
passwd johndoe
```

### 4.5 The `/etc/inittab` File

**Programs & Packages**:

- `adam(8)` from `adam`
- `cp(1)` from the `system:coreutils` provider (`coreutils`, `sbase`, `pxbase`)
- `vim(1)` from `vim`
- `nano(1)` from `nano`

> [!IMPORTANT]
> The `suckless` and `suckless-minimal` sets do not use `/etc/inittab`. Instead, they use the `/etc/rc.init`, `/etc/rc.poweroff`, and `/etc/rc.reboot` scripts.
>
> Use the [Morpheus Init Scripts](https://git.2f30.org/fs/files.html) as a reference for writing your own.

The `adam(8)` init system uses a file called `inittab` to initialize processes that the system requires to function normally.

Copy `/usr/share/adam/examples/inittab` to `/etc/inittab` using `cp(1)`:

```sh
cp /usr/share/adam/examples/inittab /etc/inittab
```

> [!TIP]
>
> [System Initialization & Service Management # 1.1 The Init Table](./init-and-services.md#11-the-init-table) presents a more correct reference `/etc/inittab` for most HxS systems.

Use the editor provided by the system to modify `/etc/inittab`:

```sh
vim /etc/inittab
```

> [!NOTE]
> The `gnu` set provides `nano(1)` instead of `vim(1)`, whereas the `suckless`, `minimal`, and `suckless-minimal` sets do not provide an editor at all.

> [!TIP]
> On HxS systems where `xpt(8)` supports networking, install `vim(1)` using:
>
> ```sh
> xpt -in vim
> ```

### 4.6 OpenRC

**Programs & Packages**:

- `xpt(8)` from `xpt`

> [!NOTE]
> [System Initialization & Service Management # 2. Service Management](./init-and-services.md#2-service-management) describes the usage and configuration of OpenRC more thoroughly, this section is designed only to guide the user through installing and configuring OpenRC.

As described in [System Initialization & Service Management # 2. Service Management](./init-and-services.md#2-service-management). The `openrc` package provides a dependency-based service manager.

Install with `xpt(8)`:

```sh
xpt -in openrc
```

#### 4.6.1 Integrating with `adam`

Add the following entries to `/etc/inittab`:

```inittab
si::sysinit:/usr/sbin/openrc sysinit
rc::wait:/usr/sbin/openrc boot
de:2345:wait:/usr/sbin/openrc default
sn:S:wait:/usr/sbin/openrc single
rb::reboot:/usr/sbin/openrc reboot
st::shutdown:/usr/sbin/openrc shutdown
```

#### 4.6.2 Device Manager

**Programs & Packages**:

- `eudev`
- `rc-update(8)` from `openrc`
- `xpt(8)` from `xpt`

The `eudev` package provides a standalone device manager, install with `xpt(8)`:

```sh
xpt -in eudev
```

Enable at boot using `rc-update(8)`:

```sh
rc-update add udev sysinit
rc-update add udev-trigger sysinit
```

### 4.7 System Networking

**Programs & Packages**:

- `adam(8)` from `adam`
- `dhcpcd(8)` from `dhcpcd`
- `rc-update(8)` from `openrc`

To identify the system in the network, `adam(8)` reads the `/etc/hostname` file and sets its contents as the system's hostname.

Set the system's hostname in `/etc/hostname` using:

```sh
echo "hxs" >/etc/hostname
```

> [!TIP]
> To execute the DHCP client (`dhcpcd(8)`) on boot, enable the service with `rc-update(8)`
>
> ```sh
> rc-update add dhcpcd default
> ```

### 4.8 The Filesystem Table

**Programs & Packages**:

- `blkid(8)` from `util-linux`

The `/etc/fstab` file is used to specify which filesystems to mount at boot time.

Each partition is assigned a UUID. To look up all partitions and their UUIDs, use `blkid(8)`:

```sh
blkid
```

Example `/etc/fstab` file:

```fstab
# view fstab(5) from util-linux for further information on the /etc/fstab file
# fs mp fstype mntops dump pass
UUID=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx / ext4 rw,relatime 0 1
UUID=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx /boot/efi vfat rw,relatime,utf8 0 2
UUID=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx none swap sw 0 0
# /usr/swap0 none swap sw 0 0
```

### 4.9 Timezone And The Hardware Clock

**Programs & Packages**:

- `ln(1)` and `ls(1)` from the `system:coreutils` provider (`coreutils`, `sbase`, `pxbase`)
- `hwclock(8)` from `util-linux`

Configure the system timezone by linking the appropriate timezone file to `/etc/localtime`

To view the available timezones, use `ls(1)` on `/usr/share/zoneinfo`:

```sh
ls /usr/share/zoneinfo
```

Use `ln(1)` to link the timezone file to `/etc/localtime`.

e.g. To set `UTC` as the system timezone using `ln(1)`:

```sh
ln -sf /usr/share/zoneinfo/UTC /etc/localtime
```

Use `hwclock(8)` to generate `/etc/adjtime`:

```sh
hwclock -w
```

## 5. Making the System Bootable

### 5.1 Installing a Kernel

**Programs & Packages**:

- `linux`
- `xpt(8)` from `xpt`

The `linux` package contains a `7.3.4-hxs` kernel, install it using `xpt(8)`:

```sh
xpt -in linux
```

### 5.2 Installing a Bootloader

**Programs & Packages**:

- `grub-mkconfig(8)`, `grub-install(8)` from `grub-efi`

So far, the system is not bootable. The `grub-efi` package provides the `GNU Grand Unified Bootloader`. Install it to the `EFI System Partition` using `grub-install(8)`:

```sh
grub-install \
    --target=x86_64-efi \
    --bootloader-id=HxS \
    --efi-directory=/boot/efi
```

If you attempt to boot to `GRUB`, you will find a bare `grub>` prompt. This is because there are no boot entries configured. Use `grub-mkconfig(8)` to generate a `/boot/grub/grub.cfg` file:

```sh
grub-mkconfig -o /boot/grub/grub.cfg
```

## 6. Reboot

**Programs & Packages**:

- `ecw(8)` from `xpt`
- `reboot(8)` from `adam`
- `swapoff(8)`, and `umount(8)` from `util-linux`

Exit `ecw(8)` by closing the interactive shell:

```sh
# exit
exit
```

> Alternatively, use the `Ctrl-D` shortcut to send an `EOF` signal to the shell, thus closing it.

If swap was configured and enabled in [2.1 The Swap Partition](installation.md#21-the-swap-partition), disable it using `swapoff(8)`:

```sh
swapoff /dev/sda3 # or /mnt/usr/swap0
```

Unmount the filesystem recursively using `umount(8)`:

```sh
umount -R /mnt
```

Use `reboot(8)` from adam to restart the system:

```sh
reboot
```

The first boot is expected to show something similar to the following:

```stdout
hxs login:
```

Type the username, and then the password of the user created in [4.4 Users](./installation.md#44-users). Alternatively, log in as `root`.

## 7. After Install

Some users may benefit from the [Post-Install Recommendations](./post-install.md) chapter, which outlines potential next steps for most HxS systems.

You may want to familiarize yourself with [the HxS PackageTracker](./packagetracker.md) or the system's [Initialization & Service Management](./init-and-services.md).

Additionally, the [Wayland](./wayland.md) chapter outlines how to setup a mildly complete graphical environment in an HxS system.
