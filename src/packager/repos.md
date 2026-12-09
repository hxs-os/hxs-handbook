# Managing Repositories

**Programs & Packages**:

- `xpt.index(5)` from `xpt`

At its core, an `xpt` repository is an HTTP-hosted directory containing an `xpt.index`.

The `xpt.index(5)` file contains the names, versions, checksums, and URLs to packages, using the following syntax:

```
name|version|arch|depends|url|sha256
```

**Fields**:

- `name`: Package Name
- `version`: Package Version
- `arch`: Machine architecture the package runs on
- `depends`: Comma-separated list of package dependencies that must be installed
- `url`: Network URL for the package archive
- `sha256`: Checksum to validate the integrity of the downloaded package

Essentially, an `xpt.index(5)` is a pointer to packages. It contains very little information about the packages themselves, which `xpt(8)` must fetch for further information.

## 1. `rig(1)`: Repository Index Generator

**Programs & Packages**:

- `rig(1)` from `xpt`

The `rig(1)` utility walks a directory and outputs an `xpt.index(5)` file.

e.g. To walk a directory recursively and save the outputs to `xpt.index`:

```sh
rig -r -o xpt.index -u https://repo.example.com -d ./dir
```

**Flags**:

- `-r`: Recursive
- `-o xpt.index`: Write to `xpt.index`
- `-u https://repo.example.com`: Prefix `https://repo.example.com` in `url` to the packages
- `-d dir`: Walk the `dir` directory

`rig(1)` does not support filtering or version pinning.

## 2. `xpt-mkindex(1)`

**Programs & Packages**:

- `xpt-mkindex(1)` from `hxs-xpt-scripts`

The `xpt-mkindex(1)` utility reads a manifest and searches for the `xpt` packages declared in it, by name and version.

e.g. To create an `xpt.index` from a specific manifest using a given pool:

```sh
xpt-mkindex -m manifest.json -p pool >xpt.index
```

Unlike `rig(1)`, `xpt-mkindex(1)` uses a manifest that declares packages to search, but has a more opinionated structure.

`xpt-mkindex(1)` uses a pool-based directory tree, which is easier to use for multiple indexes but might be overkill for simplicity.

`xpt-mkindex(1)` urls are built with the following syntax:

```
BASE_URL/ARCH/NAME-VERSION.xpt
```

### 2.1 Manifests

An `xpt-mkindex(1)` manifest is written in JSON, and functions as a registry of information about the repository, from which the index will be created.

It requires the following keys to be present:

- `version`: An integer for the manifest version, (`1`)
- `suite`: The release channel or suite
- `arch`: The target architecture of the packages
- `base_url`: Base URL from which package locations will be built using the pattern above
- `packages`: A key-value map of packages and the respective versions pinned

The following manifest serves as a useful reference:

```json
{
  "version": 1,
  "suite": "26a4",
  "arch": "x86_64",
  "base_url": "https://main.hxs.juanvel400.com",
  "packages": {
    "adam.static": "0.3.0",
    "pxbase.static": "0.6.0",
    "rswc.static": "0.1.0",
    "shush.static": "0.2.0",
    "sharbase.static": "0.2.0",
    "xpt.static": "0.14.0"
  }
}
```

> [!NOTE]
> This example is derived from a trimmed version of [https://main.hxs.juanvel400.com/archive/26a4/x86_64/manifest.json](https://main.hxs.juanvel400.com/archive/26a4/x86_64/manifest.json) at the time of writing.
