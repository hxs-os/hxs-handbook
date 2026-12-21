# Introduction

HxS is a `musl`-based Linux distribution for x86_64 UEFI machines, built around its own collection of first-class packages, while additionally providing GNU packages for compatibility and reliability.

The [HxS Compared to Other Operating Systems](./comparison.md) chapter compares HxS with other popular operating systems.

## 1. Philosophy

The HxS Project embraces a philosophy of correctness, minimalism, and simplicity. Inspired by communities such as [suckless](https://suckless.org/philosophy/) and traditional UNIX® design.

## 2. First Steps

For most users, install HxS using the [Installation Guide](./installation.md), which outlines how to install HxS in most x86_64 UEFI machines.

The [Getting HxS](./getting-hxs.md) chapter describes various methods of obtaining a built HxS system, such as container images, ISO images, or manual bootstrapping.

## 3. Release Model

HxS uses a rather unconventional release model similar to [Debian GNU/Linux](https://debian.org) and [Arch Linux](https://archlinux.org).

The `living` channel provides the latest versions of the HxS packages, following upstream closely. It is used to test and experiment with package releases, and is prone to breaking. This channel serves as a constantly evolving version of HxS.

The `stable` channel is designed to follow the latest frozen release of HxS. This channel is far less prone to breaking, but not immune.

Previous versions of HxS are pinned. They may receive security updates but do not receive updated packages.

> View [Post-Install Recommendations / 2. The HxS Binary Repositories](./post-install.md#2-the-hxs-binary-repositories) for the respective repositories.
