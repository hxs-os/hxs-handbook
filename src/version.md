# HxS Version

This Handbook describes HxS version `26a5`, codenamed `Roses`.

> [!NOTE]
> `26a5` is still a living release, as described in [Introduction # 4. Release Model](./introduction.md#4-release-model).

## `26a5`: What's new since `26a4`

This release focuses on porting major language toolchains, such as `rustc` and `go`, and consolidating the system's base.

- `standard`: Replaced `dash` with `mksh` as the default shell
- Ported `nftables`, `libmnl`, `libnftnl`, `libmd`, `libbsd`, `usc`, `rustc`, `rust-bindgen`, `rust-mdbook`, `nettle`, `libusb`, `openntpd`, `tcsh`, `pciutils`, `go`, `libgpg-error`, and `libgcrypt`
- Dropped `sbase`, `sinit`, and `ubase`, including their static variants

The following packages have been updated:

| Package                  | Old Version | New Version |
| ------------------------ | ----------- | ----------- |
| `linux`, `linux-headers` | `7.3.8`     | `7.4`       |

## `26a4`: What's new since `26a3`

- Dropped sets `suckless` and `suckless-minimal`
- Replaced the set system with `base`, `base-gnu`, and `base-minimal` meta-packages
- New packages include: `fastfetch`, `help2man`, `hxs-man-pages`, `man-pages-posix`, `xpt.bootstrapper`
- `bash-5.3`: Patches 001 through 020 from [upstream](https://ftp.gnu.org/gnu/bash/bash-5.3-patches)

The following packages have been updated:

| Package                  | Old Version  | New Version  |
| ------------------------ | ------------ | ------------ |
| `adam`, `adam.static`    | `0.3.0`      | `0.4.0`      |
| `automake`               | `1.19`       | `1.20`       |
| `bc`                     | `1.08.1`     | `1.08.2`     |
| `ca-certificates`        | `2026.09.25` | `2026.12.03` |
| `curl`                   | `8.22.0`     | `8.24.0`     |
| `expat`                  | `2.10.0`     | `2.11.0`     |
| `hello`                  | `0.1.3`      | `0.1.5`      |
| `linux`, `linux-headers` | `7.3.4`      | `7.3.8`      |
| `openssl`                | `4.0.3`      | `4.1.1`      |
| `patch`                  | `2.8`        | `2.8.1`      |
| `xz`                     | `5.8.4`      | `5.8.5`      |

## `26a3`: What's new since `26a2`

- Linux: `7.2.9` -> `7.3.4`
- Added a Kernel Package
- `xpt`: `0.13.2` -> `0.14.1`
- `hxsbootstrap`: `0.1.0` -> `0.2.0`
- Wayland Packages (`wayland`, `wlroots`, `sway`, `dwl`, etc.)
- Tons of new packages added
- `openrc` service management
- Sets: `gnu`
- Subsets: `efi`
- `musl`: Patch for `CVE-2026-107891`

## hxs-base

This release uses `hxs-base-0.5.0`.

`hxs-base` contains core system files, including `os-release`, `lsb-release`, a set of default licenses, and other files deemed important for the system.

## Versioning Model

Each HxS release contains an identifier. Unlike [Semantic Versioning](https://semver.org), this identifier encodes the year, life cycle, and iteration.

Each component of, e.g. `26a5`, means:

- `26`: The last two digits of the release year, that is, 2026
- `a`: Short for Alpha
- `5`: Fifth iteration of the Alpha cycle of the year

Where the life cycle can be:

- `a` for Alpha: An early, experimental iteration of the release, expected to break
- `b` for Beta: A feature-complete iteration of the release, less prone to breaking
- `rc` for Release Candidate: A Beta release that has the potential of becoming a stable release

Stable releases are published once per year with no life cycle or iteration suffix.

### Example Versions

- `26a3`: 2026 Third Alpha
- `26b1`: 2026 First Beta
- `26rc2`: 2026 Second Release Candidate
- `26`: 2026 Stable
