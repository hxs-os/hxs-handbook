# Package Management

**Programs & Packages**:

- `xpt(8)` from `xpt`

HxS provides a package-management suite named `xpt(8)`. It is designed as a relatively simple package manager built around `.xpt` packages, which are essentially zstd-compressed tarballs.

## 1. Basic Package Management

### 1.1 Install a Package File

Install an `.xpt` package using the `install` subcommand:

```sh
xpt install hello-0.1.3.xpt
```

### 1.2 Uninstall a Package

Uninstall a package using the `remove` subcommand, followed by a list of package names to be removed:

```sh
xpt remove hello libfoo
```

### 1.3 Query a Package

Find information about an installed package using the `show` subcommand:

```sh
xpt show hello
```

### 1.4 Get a Package Version

Get the version string of an installed package using the `show` subcommand with the `-V` flag:

```sh
xpt show -V hello
```

### 1.5 Get Package Tree

Get a list of files installed by a package using the `show` subcommand with the `-f` flag:

```sh
xpt show -f hello
```

### 1.6 List Installed Packages

List the packages currently installed in the system using the `list` subcommand:

```sh
xpt list
```

The output should be similar to this:

```
PACKAGE              VERSION
------------------------------
  pkg1                 0.62.4
  pkg2                 1.15
  pkg3                 4.14
>> 3 packages installed
```

## 2. Networking

> [!NOTE]
> `xpt.static` builds do not provide networking, view [Installation Guide / 4.3 The Package Manager](./installation.md#43-the-package-manager) on replacing `xpt.static` with `xpt`

### 2.1 The `/etc/xpt.d/index` File

This file is used to specify which remote repositories `xpt` must fetch to retrieve package databases.

**Example `/etc/xpt.d/index`**:

```

https://main.hxs.juanvel400.com/archive/living/x86_64

```

### 2.2 Synchronizing Repositories

Use the `sync` subcommand to refresh the package databases with the repository indexes:

```sh
xpt sync
```

### 2.3 Installing a Network Package

Install a network package by specifying its name to the `install` subcommand:

```sh
xpt install hello
```

`xpt(8)` will automatically resolve its name to a package in the network.

## 3. Extras

### 3.1 Custom Destinations

The `-d dir` flag allows packages to be installed in a different root.

It is used by `hxsbootstrap(1)` to bootstrap packages.

### 3.2 Quiet Output

Use the `-q` flag to suppress most informative output in the `install` and `remove` subcommands, errors are still shown.

### 3.3 `NO_COLOR`

`xpt(8)` is compliant with [`NO_COLOR`](https://no-color.org/).

Setting the `NO_COLOR` environment variable will suppress colorized output.
