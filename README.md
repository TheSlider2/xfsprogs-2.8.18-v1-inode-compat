# xfsprogs 2.8.18 — V1 inode compatibility patches

This repository contains a small set of compatibility patches for building **xfsprogs 2.8.18** on an older Linux environment.

The original motivation was to inspect and recover data from an XFS filesystem containing legacy V1 inodes. Modern versions of xfsprogs may report that V1 inodes are unsupported.

These patches do not add V1 inode support to modern xfsprogs. They help build the older 2.8.18 tools, which can inspect this legacy filesystem format.

## Contents

| Patch | Purpose |
|---|---|
| `0001-add-missing-system-headers.patch` | Adds missing system header includes |
| `0002-fix-libtool-compiler-tag.patch` | Explicitly identifies the compiler tag when invoking libtool |
| `0003-skip-autoconf-regeneration.patch` | Prevents an unnecessary Autoconf regeneration during configuration |

## Applying the patches

Start with a clean copy of the xfsprogs 2.8.18 source.

From the root of the extracted source tree, apply the patches in order:

```bash
patch -p1 < /path/to/patches/0001-add-missing-system-headers.patch
patch -p1 < /path/to/patches/0002-fix-libtool-compiler-tag.patch
patch -p1 < /path/to/patches/0003-skip-autoconf-regeneration.patch
```

Replace `/path/to/patches/` with the actual location of this repository's `patches` directory.

## Compatibility changes

The patches make these changes:

- Add missing declarations from `<sys/stat.h>`, `<sys/types.h>`, and `<sys/sysmacros.h>`.
- Add the `--tag=CC` option to libtool compile and link invocations.
- Avoid regenerating the existing `configure` script with a newer Autoconf version.

The original source files are otherwise left unchanged.

## Tested environment

The patched source was built and used in the following environment:

- SystemRescue 5.3.2
- Linux kernel 4.14.80
- GCC 7.3.0
- xfsprogs 2.8.18

The build was configured with:

```bash
LOCAL_CONFIGURE_OPTIONS="--enable-gettext=no"
```

The `xfs_db` and `xfs_repair` tools were built successfully.

Other distributions, compilers, and build environments have not necessarily been tested.

## Important recovery precautions

These tools are old. Their ability to understand legacy filesystem metadata does not mean that they can safely repair every damaged filesystem.

For data recovery:

1. Preserve the original disks.
2. Work from disk images or copies whenever possible.
3. Assemble RAID arrays read-only when appropriate.
4. Use read-only inspection tools first.
5. Do not run `xfs_repair` against original recovery media.

A successful build is not proof that filesystem repair will be safe or successful.

## Scope

This repository contains compatibility patches, not a complete copy of xfsprogs.

The patches are intended to be applied to the original xfsprogs 2.8.18 source. They are not intended for modern xfsprogs releases.

Contributions, additional test results, and corrections are welcome.
