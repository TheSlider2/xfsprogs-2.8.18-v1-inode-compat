# Build and testing

These instructions describe the environment in which the compatibility patches were tested.

## Build environment

- SystemRescue 5.3.2
- Linux kernel 4.14.80
- GCC 7.3.0
- xfsprogs 2.8.18
- Architecture: x86_64
- Hardware: AMD Athlon II X4 640

## 1. Prepare the source

Obtain and extract the original xfsprogs 2.8.18 source archive:

```bash
tar -xzf xfsprogs_2.8.18-1.tar.gz
cd xfsprogs-2.8.18
```

Apply the three patches from this repository, in order:

```bash
patch -p1 < /path/to/patches/0001-add-missing-system-headers.patch
patch -p1 < /path/to/patches/0002-fix-libtool-compiler-tag.patch
patch -p1 < /path/to/patches/0003-skip-autoconf-regeneration.patch
```

Replace `/path/to/patches/` with the actual path to this repository's `patches` directory.

## 2. Configure

Disable gettext support if the build environment does not provide the required message-formatting tools.

Run the existing configure script from the source directory:

```bash
./configure \
  --prefix=/ \
  --exec-prefix=/ \
  --sbindir=/sbin \
  --bindir=/usr/sbin \
  --libdir=/lib \
  --libexecdir=/usr/lib \
  --enable-lib64=yes \
  --includedir=/usr/include \
  --mandir=/usr/share/man \
  --datadir=/usr/share \
  --enable-gettext=no
```

## 3. Build the tools

Build the two tools individually:

```bash
make -C db
make -C repair
```

The resulting executables should be:

```text
db/xfs_db
repair/xfs_repair
```

Check their versions:

```bash
db/xfs_db -V
repair/xfs_repair -V
```

## 4. Recovery precautions

The successful build demonstrates that the patched source compiles in the tested environment. It does not establish that `xfs_repair` can safely repair a particular damaged filesystem.

For recovery work:

1. Preserve the original disks.
2. Work from disk images or disposable copies whenever possible.
3. Assemble RAID arrays read-only when appropriate.
4. Start with read-only inspection using `xfs_db`.
5. Never run repair operations against original recovery media.

A successful build is not proof that filesystem repair will be safe or successful.

