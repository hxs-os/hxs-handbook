# Preface

> [!IMPORTANT]
>
> The HxS Handbook is largely unfinished, prone to inaccuracies, inconsistencies, typos, and potentially misleading information.

## 1. Purpose

The HxS Handbook is designed to guide a user through the installation, management, recovery, and extension of an HxS Linux system.

## 2. Organization

This book is split into chapters, ordered as a walkthrough of the life cycle of an HxS system.

This book is intended to be followed in the order it was issued, as it walks the user through the installation, configuration, and administration of the system.

The first chapter, [1. Introduction](./introduction.md), describes the architecture and philosophy of the HxS system, while the second chapter, [2. HxS Version](./version.md), outlines the HxS versioning model and a changelog since the previous version.

The third chapter, [3. Getting HxS](./getting-hxs.md), lists the current methods for obtaining a working HxS system, such as OCI containers or the `hxsbootstrap(1)` utility.

The fourth, and most important chapter, [4. Installation Guide](./installation.md), describes how to install HxS in an x86_64 machine.

After the fourth chapter, the book can be followed in no specific order.

The fifth chapter, [5. Post-Install Recommendations](./post-install.md), contains well-assessed suggestions on extending an HxS system.

[6. Package Management](./xpt.md) describes how to use the `xpt` package-management system, while [7. Using PackageTracker](./packagetracker.md), tells the user how to use the PackageTracker tree.

The eighth chapter, [8. Using Wayland](./wayland.md), installs a Wayland-based Graphical Environment on the system.

[9. System Initialization & Service Management](./init-and-services.md) describes the `adam` init system and the `openrc` service management.

[10. System Recovery](./recovery.md) outlines a simple way to create a recovery disk, useful to recover an HxS installation.

The Packager's Manual, starting with [11. Introduction to the Packager's Manual](./packager/introduction.md), explains how to work with the HxS packagement architecture, that is, repositories, packages, builds, and formulae.

Finally, [HxS Compared to Other Operating Systems](./comparison.md) draws a comparison between HxS and other operating systems.

## 3. Conventions Used in This Book

### 3.1 Manpage Notation

`name(section)` represents a manual page, that is, a reference on the usage of a certain utility, file format, or system interface.

Manual pages are split by sections; common sections are:

0. Introductory Material (e.g. `intro(0)`)
1. General Commands (tools and utilities) (e.g. `sed(1)`)
2. System Calls and Error Numbers (e.g. `write(2)`)
3. Library Functions (e.g. `printf(3)`)
4. Device Drivers (e.g. `tty(4)`)
5. File Formats (e.g. `passwd(5)`)
6. Games (e.g. `rogue(6)`)
7. Miscellaneous Information (e.g. `boot(7)`)
8. System Maintenance and Operation Commands (e.g. `mount(8)`)
9. Kernel Internals (e.g. `strscpy(9)`)

Additional sections used by particular systems and collections include `1p`, `n`, `3head`, etc.

> [!NOTE]
> Manual sections `0` and `9` are unconventional
>
> Only the sections `1` through `8` are officially recognized by most systems

### 3.2 `Programs & Packages` Lists

At the beginning of most sections is a **Programs & Packages** list. This list contains packages mapped by programs, provides, or files referenced, a common example can be the following:

**Programs & Packages**:

- `xpt(8)` from `xpt`
- `svc:openrc:dhcpcd` from `dhcpcd`

This list is used as a reference so the user can know what packages are needed to proceed with the section.

### 3.3 Callout Blocks

Across the book, Markdown callout blocks are used, using `[!` syntax to denote a callout within a blockquote.

The following callout types are used:

- **Note:** Additional context, caveats, or implementation details
- **Tip:** Optional shortcuts, best practices, or quality-of-life improvements
- **Important:** Crucial requirements or behavioral differences that must not be overlooked
- **Warning:** Potentially destructive operations, such as formatting disks or overwriting data

## 4. License

**Copyright (c) 2026 juanvel400 ([me@juanvel400.com](mailto:me@juanvel400.com)).**

The HxS Handbook is licensed under [Creative Commons Attribution 4.0 International (`CC-BY-4.0`)](https://spdx.org/licenses/CC-BY-4.0.html).

> Code snippets authored for this handbook are also available under [0BSD](https://spdx.org/licenses/0BSD.html).

Linux® is a registered trademark of Linus Torvalds in the United States.

A sublicense for "HxS Linux" has been applied for.

UNIX® is a registered trademark of The Open Group.

HxS™ is a trademark of juanvel400.

```
welcome to HxS 26a4 'Roses'
mounting /dev
mounting /proc
mounting /sys
mounting /run
mounting /tmp
mounting /dev/pts
mounting /dev/shm
mounting /sys/firmware/efi/efivars
runlevel: 3

   OpenRC 0.64.1 is starting up HxS (x86_64)

 * /proc is already mounted                 [ ok ]
 * Caching service dependencies             [ ok ]
 * Mounting debug filesystem ...            [ ok ]
 * Mounting trace filesystem ...            [ ok ]
 * Mounting config filesystem ...           [ ok ]
 * Mounting efivarfs filesystem ...         [ ok ]
 * Remounting devtmpfs on /dev ...          [ ok ]
 * Mounting /dev/mqueue ...                 [ ok ]
 * Starting dhcpcd ...                      [ ok ]
 * Starting udev ...                        [ ok ]
 * Starting udev-trigger ...                [ ok ]

HxS 26a4 'Roses' localhost
7.3.8-hxs on x86_64 (tty1)
hxs login: root
Password:
The HxS Handbook contains detailed instructions on the system's
administration, usage and installation:

    https://handbook.hxs.juanvel400.com

HxS Linux comes with ABSOLUTELY NO WARRANTY, to the extent
permitted by applicable law.
root@hxs:~#
```
