# Building Packages

`ebs(1)` as described by [PackageTracker](./../packagetracker.md), is useful for quick, local builds, but falls short when isolation, reproducibility, and distribution are needed.

This chapter explains how to build packages using `xpt-buildpackage(8)` and `xpt-mkchroot(8)`.

> [!NOTE]
>
> This method is not recommended for persistent builds as described in [PackageTracker # 4. Persistent Builds](./../packagetracker.md#4-persistent-builds).

## 1. Creating a Template Archive

**Programs & Packages**:

- `xpt-mkchroot(8)` from `hxs-xpt-scripts`
- `doas(1)` from `opendoas`

The `xpt-mkchroot(8)` utility creates `hxs.build` archives, which contain a complete HxS GNU root filesystem to use with `xpt-buildpackage(8)`.

Running `xpt-mkchroot(8)` without arguments will create an archive named similarly to:

```
hxs.build-ARCH-VERSION.tar.zst
```

Run `xpt-mkchroot(8)` as root:

```sh
xpt-mkchroot
```

If using `doas(1)`:

```sh
doas xpt-mkchroot
```

`xpt-mkchroot(8)` uses `hxsbootstrap(1)` and `xpt(8)` under the hood to bootstrap the base system and then install essential build dependencies.

## 2. Building Packages with `xpt-buildpackage(8)`

**Programs & Packages**:

- `xpt-buildpackage(8)` from `hxs-xpt-scripts`

`xpt-buildpackage(8)` uses the template made by `xpt-mkchroot(8)` to create isolated build environments.

e.g. To build `hello-0.1.3` from PackageTracker with `xpt-buildpackage(8)`:

```sh
xpt-buildpackage /usr/tracker/hello/hello-0.1.3.ebs
```

The output package should be located in the `./out/` directory.

By default, `xpt-buildpackage(8)` uses the template archive found in `./hxs.build-ARCH-VERSION.tar.zst`, to specify another template, either use the `TEMPLATE_TARBALL` environment variable or the third positional argument:

```sh
TEMPLATE_TARBALL=TEMPLATE xpt-buildpackage /usr/tracker/hello/hello-0.1.3.ebs
xpt-buildpackage /usr/tracker/hello/hello-0.1.3.ebs [extract_dir] TEMPLATE
```

The full synopsis for the program is:

```sh
xpt-buildpackage [formula] [extract_dir] [template]
```
