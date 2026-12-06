# Writing Formulae

Packages in HxS are built using formulae, declarative shell scripts that describe a package and its build procedure.

Formulae are written in POSIX-compliant shell script for portability, that means that features exclusive or introduced by GNU bash (bashisms), or unconventional extensions are not allowed.

## 1. The Anatomy of a Formula

### 1.1 The Header

The first lines of a formula are used to identify a shell script from an `ebs(5)` formula.

The first line must always be a shebang pointing to `/bin/sh`.

```sh
#!/bin/sh
```

The next lines contain a comment (`ebs.formulae`), and declare a variable named `ebsver`, which specifies the version of the formulae syntax, that is, `1`.

```sh
#ebs.formulae
ebsver=1
```

### 1.2 Basic Package Metadata

The following variables are required by `ebs(1)`:

#### 1.2.1 `pkgname`

The `pkgname` variable defines the name of the formula.

- DO NOT use JAVA-style naming conventions such as `com.juanvel400.xpt`
- DO NOT use Human-friendly names such as `XPT Package-Management Suite`
- SUFFIXES: Separate using a dot (`.`), e.g. `xpt.static`

#### 1.2.2 `pkgver`

The `pkgver` variable defines the formula's version.

This variable does not specify the version of the formula itself, but instead of the package it is describing.

- SEMANTIC VERSIONING as defined by [SemVer 2.0.0](https://semver.org/spec/v2.0.0.html) is preferred for most packages where upstream uses it
- GIT COMMITS are used only when upstream does not tag releases
- SUFFIXES such as `p1`, `rc1`, and alike are allowed

#### 1.2.3 `pkgdesc`

The `pkgdesc` variable contains a short blurb or summary about the package.

- UPSTREAM BLURBS are preferred for most packages where available
- ACRONYM EXPANSIONS are allowed where available

#### 1.2.4 `pkgmaintainer`

The `pkgmaintainer` variable contains the name and email address of the formula maintainer.

The following syntax must be used to specify maintainers:

```
John F. Doe <johndoe@example.com>
```

In the case of more than one maintainer, the value can be separated with commas, such as:

```
John F. Doe <johndoe@example.com>, Jane P. Doe <janedoe@example.com>, ...
```

### 1.3 Source Files

The following variables are used to define a source file.

These variables are optional. If not provided, `ebs(1)` will not download any source file.

#### 1.3.1 `pkgsrc`

The `pkgsrc` variable contains a URL pointing to a file.

If this file is a `tar` or `zip` archive, it will be extracted, and if the extraction contains a single directory, the build commands will be executed from it.

#### 1.3.2 `pkgchecksum`

The `pkgchecksum` variable contains a checksum for the downloaded file. It is required if `pkgsrc` is declared.

Checksums are prefixed with the `type:` identifier to prevent `ebs(1)` from guessing.

Supported checksum types are:

- `sha1`
- `sha224`
- `sha384`
- `sha256` (Recommended)
- `sha512`
- `md5`

#### 1.3.3 `pkgsrcformat`

The `pkgsrcformat` variable explicitly declares whether the downloaded source file is an `archive` that can be extracted or a `raw` file.

By default, `ebs(1)` automatically guesses the file type and proceeds according to it.

### 1.4 Extra Package Metadata

The following variables contain extra metadata about the package, useful for identification.

#### 1.4.1 `pkghomepage`

A URL to the upstream package website.

#### 1.4.2 `pkgarch`

The architecture the package is intended for.

If not specified, default to the output of the build host's `uname -m`.

#### 1.4.3 `pkglicense`

The license the package is licensed under, supports SPDX Expressions such as:

```
GPL-3.0-or-later AND BSD-2-Clause
```

### 1.5 Dependencies, Triggers, Provides

The following variables declare the package's dependencies, triggers, and virtual packages it provides.

#### 1.5.1 `pkgdeps`

Runtime dependencies required by the package, comma-separated.

e.g.:

```
musl,zlib
```

#### 1.5.2 `pkgmakedeps`

Build dependencies required by the package to be built, comma-separated.

e.g.:

```
meson,ninja
```

Packages installed by `base-devel` are excluded, as those are implied to be available.

#### 1.5.3 `pkgcheckdeps`

Build dependencies required by the package's test suite, comma-separated.

e.g.:

```
dejagnu,perl
```

#### 1.5.4 `pkgprovides`

Virtual packages provided by the package, comma-separated.

The system uses the following categories that declare capabilities, including:

- `system:coreutils`: The core collection of system utilities (e.g. `coreutils`, `sbase`, `pxbase`)
- `system:init`: The init system (e.g. `adam`, `sinit`)
- `system:xpt`: xpt (e.g. `xpt`, `xpt.static`)
- `system:baseutils`: System-specific non-portable utilities (e.g. `util-linux`, `ubase`)
- `system:libc`: The C library, including the dynamic loader (e.g. `musl`)
- `system:ssl`: The SSL library (e.g. `openssl`)
- `ssl-certificates`: SSL Certificates used for TLS connections (e.g. `ca-certificates`)

Other categories supported are:

- `svc:manager:name`: A service, where manager is the service manager (e.g. `openrc`)
- `triggers:name`: A trigger
- `fonts:type:name`: A typeface, where type can be `otf` for OpenType or `ttf` for TrueType

A package must also declare capabilities for the libraries it contains.

#### 1.5.5 `pkgtriggers`

Triggers called by `xpt(8)`, comma-separated.

Common triggers include:

- `man` (provided by `mandoc`): Refresh the manual page database
- `info` (provided by `texinfo`): Refresh the GNU info database
- `sysusers` (provided by `shadow`): Create users specified in `/usr/share/sysusers.d`
- `shells` (provided by `hxs-base`): Refresh the `/etc/shells` file

### 1.6 Functions

#### `prepare()`

The `prepare()` function contains steps that constitute the preparation of the sources, including patches, file edits, etc.

This function is optional.

#### `build()`

The `build()` function configures the sources (e.g. `meson setup` or `./configure`) and runs the build orchestrator (e.g. `meson compile` or `make`).

#### `check()`

The `check()` function executes the package's test suite.

This function is optional and skipped if the `EBS_SKIP_CHECK` variable is defined.

#### `package()`

The `package()` function stages the package files into a directory declared in the `$pkgdir` variable.

If the program installs binaries, those must be stripped to prevent pollution.

## 2. Examples

An example of an autotools-based formula, `bash-5.3`:

```sh
#!/bin/sh

#ebs.formulae
ebsver=1

pkgname=bash
pkgver=5.3
pkgsrc=https://ftp.gnu.org/gnu/bash/bash-$pkgver.tar.gz
pkgchecksum=sha256:0d5cd86965f869a26cf64f4b71be7b96f90a3ba8b3d74e27e8e9d9d5550f31ba
pkgdesc="the GNU Bourne-Again Shell"
pkgmaintainer="juanvel400 <me@juanvel400.com>"
pkglicense="GPL-3.0-or-later"
pkghomepage="https://www.gnu.org/software/bash/"
pkgdeps="musl,ncurses"
pkgtriggers="man,info,shells"

build() {
    ./configure ${CONFIGUREFLAGS:-} --prefix=/usr --sysconfdir=/etc --localstatedir=/var \
        --with-curses --enable-year2038 --disable-rpath --enable-readline --enable-history \
        --enable-multibyte --enable-job-control --without-bash-malloc
    make
}

check() {
    make check
}

package() {
    make install-strip DESTDIR="$pkgdir"

    mkdir -p "$pkgdir/usr/share/shells.d"
    printf "/usr/bin/bash\n/bin/bash\n" >"$pkgdir/usr/share/shells.d/bash"

    rm -f "$pkgdir/usr/share/info/dir"
}
```

An example of a meson-based formula, `sway-1.12`:

```sh
#!/bin/sh

#ebs.formulae
ebsver=1

pkgname=sway
pkgver=1.12
pkgsrc=https://github.com/swaywm/sway/releases/download/$pkgver/sway-$pkgver.tar.gz
pkgchecksum=sha256:a7b1becc217433c11c6284d36bcea0687b87b77b0ed26a384565292ec321f2b1
pkgdesc="i3-compatible wayland compositor"
pkgmaintainer="juanvel400 <me@juanvel400.com>"
pkglicense="MIT"
pkghomepage="https://swaywm.org/"
pkgdeps="musl,json-c,wlroots,pango,cairo,wayland,wayland-protocols,pcre2,xkeyboard-config"
pkgmakedeps="meson,ninja"
pkgtriggers="man"

build() {
    meson setup build ${MESONFLAGS:-} \
        --prefix=/usr --sysconfdir=/etc --localstatedir=/var \
        --libdir=lib --buildtype=release -Dbash-completions=true \
        -Ddefault-wallpaper=true -Dfish-completions=true -Dgdk-pixbuf=disabled \
        -Dman-pages=enabled -Dswaybar=true -Dswaynag=true -Dzsh-completions=true \
        -Dtray=disabled
    meson compile -C build
}

check() {
    meson test -C build
}

package() {
    meson install -C build --strip --destdir "$pkgdir"
}
```
