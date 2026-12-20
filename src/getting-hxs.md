# Getting HxS

## 1. Live ISO images

Live ISO images are available in the GitHub Releases page for the [hxs-os/hxs-jobs](https://github.com/hxs-os/hxs-jobs/releases) repository.

Alternatively, tarballs containing a complete base system are available through the same method.

### 1.1 Flashing ISO images to USB flash drives

**Programs & Packages**:

- `lsblk(8)` from `util-linux`

You might want to identify the drive to use with `lsblk(8)`:

```sh
lsblk
```

#### 1.1.1 Using common user utilities

The following utilities can be used to write ISO images to block devices. In HxS, they are provided through `system:coreutils`, which, depending on the set, can be `pxbase`, GNU `coreutils`, or `sbase`.

> [!WARNING]
> The examples use `/dev/sdb` as the example block device for the drive, be sure to replace it with the matching block device.

Ensure synchronizing pending writes using `sync(8)`:

```sh
sync
```

##### 1.1.1.1 Using `dd(1)`

The `dd(1)` utility can be used to write the contents of an ISO image to a device.

e.g. To flash `hxs.live-VERSION-x86_64.iso` to `/dev/sdb`

```sh
dd if=hxs.live-VERSION-x86_64.iso of=/dev/sdb bs=4M
```

**Flags**:

- `if=IN`: Read the contents of `IN`
- `of=OUT`: Write the contents to `OUT`
- `bs=BYTES`: Read the contents in chunks of `BYTES`

##### 1.1.1.2 Using `cat(1)`

The `cat(1)` utility reads the contents of a file, by redirecting its output to the USB block device.

e.g. To flash `hxs.live-VERSION-x86_64.iso` to `/dev/sdb`

```sh
cat hxs.live-VERSION-x86_64.iso >/dev/sdb
```

## 2. OCI Container Images

The following HxS containers are available through the `ghcr.io` registry

- `hxs-os/hxs.standard`: HxS with the `standard` flavor
- `hxs-os/hxs.gnu`: HxS with the `gnu` flavor
- `hxs-os/hxs.minimal`: HxS with the `minimal` flavor

The following containers are available but deprecated:

- `hxs-os/hxs.suckless`: HxS with the `suckless` flavor
- `hxs-os/hxs.suckless-minimal`: HxS with the `suckless-minimal` flavor

e.g. With `podman(1)`:

```sh
podman pull ghcr.io/hxs-os/hxs.standard
podman run --rm -it ghcr.io/hxs-os/hxs.standard
```

> [!TIP]
> All images have the following tags
>
> - `:latest`: The latest available release
> - `:VERSION`: A pinned release

## 3. Using `hxsbootstrap(1)`

**Programs & Packages**:

- `hxsbootstrap(1)` from `hxsbootstrap`

The `hxsbootstrap(1)` bootstraps an HxS base system via `xpt(8)`.

e.g. To bootstrap a HxS `gnu` living System:

```sh
hxsbootstrap \
    -x \
    -d rootfs/ \
    -s gnu \
    -S vim -S base-devel \
    -v living
```

**Flags**:

- `-x`: Use the system's `xpt(8)`, without it, `hxsbootstrap(1)` downloads and uses `xpt.bootstrapper`
- `-d rootfs/`: Bootstrap the system in the `rootfs/` directory
- `-s gnu`: Use the GNU base system, as described in [Installation Guide # 3.1.2 `base-gnu`](./installation.md#312-base-gnu)
- `-S vim -S base-devel`: Additionally install the `vim` and `base-devel` packages
- `-v living`: Use the `living` channel
