## Introduction

At [Endless Software Solutions](https://es.slutions) we have a PA-RISC 1.1 system (called gecko). It is a HP 9000/712 running HP-UX B.11.00. It is a 32-bit system. Unfortunately, finding pre-built packages for this system is hard as most 32-bit HP-UX code is built for PA-RISC 2.0. So,. not wanting to go through the whole process of building a post-5.6.1 Perl on this system it was decided to get creative a use Merjin Brand's PH-UX 10.20 Perl 5.8.0 build.

We encounters (as we expected) some problems with shared libraries:

- **Version check.** The binary requires `libpthread` version 70 or later. 11.00's copy is older, so the loader stops with `Invalid version for shared library`.
- **Startup.** 11.00's `libpthread` expects 11.00's `libc.2`, but this Perl uses `libc.1`. The result is `Pthread internal error`.

This Perl is built without threads (`usethreads='undef'`) and imports no `pthread` functions. The patch therefore points that dependency at `/usr/lib/libsec.1`, a library Perl already loads, so `libpthread` is never loaded.

## Download

The kit is in the Perl section of [Merijn Brand's HP-UX archive](https://mirrors.develooper.com/hpux/). 

| Item | Value |
| --- | --- |
| File | [perl-5.8.0-gcc-3.2-10.20-pa11-ora.tbz](https://mirrors.develooper.com/hpux/perl-5.8.0-gcc-3.2-10.20-pa11-ora.tbz) |
| Size | 13,870,952 bytes |
| SHA-256 | `6cff513769fd3a3bcd75112367e1e3d245a69f6a0929d47952f09af66980d250` |
| Target | HP-UX 10.20, PA-RISC 1.1, 32-bit, install prefix `/opt/perl` |
| Original `bin/perl` | 1,654,332 bytes, SHA-256 `29da602c2bde18d27bbb1332b0b1f0223750194427c852782095ce9c05039cfc` |
| Patched `bin/perl` | SHA-256 `63a470036ff54ed6efe852ed36d4405df067c2c49af0561bf7c248a2166c7161` |

```sh
curl -LO https://mirrors.develooper.com/hpux/perl-5.8.0-gcc-3.2-10.20-pa11-ora.tbz
shasum -a 256 perl-5.8.0-gcc-3.2-10.20-pa11-ora.tbz
```

## Prepare the kit

Our HP-UX 11.00 has no `bzip2`. We are stuck in the same place here. All the pre-built binaries are for PA-RISC 2.0. So die first ecompress the kit to a plain tar on another system Linux, macOS, etc. Then extract the `perl` binary so it can be patched. Paths inside the tar are relative (`bin/`, `lib/`, `man/`).

```sh
bzip2 -dkc perl-5.8.0-gcc-3.2-10.20-pa11-ora.tbz > perl-5.8.0-pa11.tar
mkdir x && tar -xf perl-5.8.0-pa11.tar -C x
file x/bin/perl          # PA-RISC1.1 shared executable dynamically linked
cp x/bin/perl perl.patched
```

Extract the whole tar, not just `bin/perl`. `bin/perl` is stored as a hard link to `bin/perl5.8.0`, and extracting it on its own fails.

## Patch the perl binary

The binary is in HP's SOM format. Its shared-library list (in the `$SHLIB_INFO$` subspace) records each library's path and the minimum version, or "highwater mark", it needs. Both changes are to the `libpthread` entry:

| # | File offset | Original bytes | New bytes | Effect |
| --- | --- | --- | --- | --- |
| 1 | `0x5f0ea` | `00 46` (70) | `00 00` (0) | Clears the required library version |
| 2 | `0x70468` | `/usr/lib/libpthread.sl\0` (23 bytes) | `/usr/lib/libsec.1` + 6 × `\0` | Loads `libsec.1` instead of `libpthread` |

Save this as `patch-perl.py`:

```python
#!/usr/bin/env python3
"""Patch Merijn Brand's perl-5.8.0 PA-RISC 1.1 (HP-UX 10.20) binary so it runs on HP-UX 11.00.
Usage: python3 patch-perl.py <perl-binary>   (patches the file in place)"""
import sys
path = sys.argv[1]
d = bytearray(open(path, 'rb').read())

# 1. libpthread shared-library list entry: required version (highwater) 70 -> 0
off = 0x5f0ea
assert d[off:off+2] == b'\x00\x46', 'unexpected bytes at 0x5f0ea'
d[off:off+2] = b'\x00\x00'

# 2. Library name used by that entry: /usr/lib/libpthread.sl -> /usr/lib/libsec.1 (NUL padded)
off = 0x70468
old, new = b'/usr/lib/libpthread.sl\x00', b'/usr/lib/libsec.1'
assert d[off:off+len(old)] == old, 'unexpected bytes at 0x70468'
d[off:off+len(old)] = new + b'\x00' * (len(old) - len(new))

open(path, 'wb').write(d)
print('patched', path)
```

Run it and check the result:

```sh
python3 patch-perl.py perl.patched
shasum -a 256 perl.patched     # 63a470036ff54ed6efe852ed36d4405df067c2c49af0561bf7c248a2166c7161
cmp -l x/bin/perl perl.patched # 11 bytes differ
file perl.patched              # still PA-RISC1.1 shared executable
```

The script checks the original bytes before changing anything. It works only on this exact binary; any other build will have different offsets.

## Install on HP-UX B.11.00

1. From the Linux/macOS/etc. host, ftp (yeah, B.11.00 is from a long time ago ago) the patched perl and the tar file to the HP-UX system. Don't forget binary mode! We put the files in the /tmp directory.

2. On the HP-UX system, as root, unpack the kit and replace the binary. `perl5.8.0` is a hard link to `perl`, so it is re-created:

   ```sh
   mkdir -p /opt/perl
   cd /opt/perl && tar xf /tmp/perl-5.8.0-pa11.tar
   cd /opt/perl/bin
   mv perl perl.orig
   cp /tmp/perl.patched perl
   chmod 555 perl
   rm perl5.8.0 && ln perl perl5.8.0
   ```

3. Add Perl to the environment. For just yourself, put the following into `~/.profile`:

   ```sh
   PATH=/opt/perl/bin:$PATH
   MANPATH=/opt/perl/man:$MANPATH
   export PATH MANPATH
   ```

   To add this to the environment of all ssers, add `/opt/perl/bin` near the start of `/etc/PATH` and `/opt/perl/man` to `/etc/MANPATH`. It must come before `/usr/contrib/bin`, which holds the old Perl 4 that ships with HP-UX B.11.00.

## Verify

```sh
/opt/perl/bin/perl -v            # This is perl, v5.8.0 built for PA-RISC1.1
/opt/perl/bin/perl -e 'print "ok\n"'
/opt/perl/bin/perl -MPOSIX -MSocket -MFile::Find -e 'print "modules ok\n"'
chatr /opt/perl/bin/perl         # shared library list: libsec.1 appears twice, no libpthread
```