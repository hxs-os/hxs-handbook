# Getting HxS

## 1. OCI Container Images

The following HxS containers are available through the `ghcr.io` registry

- `hxs-os/hxs.standard`: HxS with the `standard` flavor
- `hxs-os/hxs.gnu`: HxS with the `gnu` flavor
- `hxs-os/hxs.suckless`: HxS with the `suckless` flavor
- `hxs-os/hxs.minimal`: HxS with the `minimal` flavor
- `hxs-os/hxs.suckless-minimal`: HxS with the `suckless-minimal` flavor

e.g. with `podman(1)`:

```sh
podman pull ghcr.io/hxs-os/hxs.standard
podman run --rm -it ghcr.io/hxs-os/hxs.standard
```

> [!TIP]
> All images have the following tags
>
> - `:latest`: The latest available release
> - `:VERSION`: A pinned release

## 2. Using `hxsbootstrap(1)`

**Programs & Packages**:

- `hxsbootstrap(1)` from `hxsbootstrap`

The `hxsbootstrap(1)` utility allows bootstrapping a base HxS system by retrieving set lists and installing packages into a directory.

e.g. to bootstrap a HxS `gnu` living System:

```sh
hxsbootstrap \
    -x \
    -d "$(mktemp -d)" \
    -s gnu
    -v living
```
