Currently, we use combination of `spectool`, `mock` and `mockchain` to build our packages.

These tools generally "work," but with significant caveats:

 1. Sources and patches must live in the same directory at build time, making it difficult to keep certain things in version control (ie: patches) and certain things outside of source control (ie: tarballs).
 2. Building an SRPM with `mock` takes a significant amount of time which is directly related to the size of packaged items, and rebuilds the SRPM even if neither the spec file nor the sources nor the patches have changed, wasting a significant amount of time.
 3. Building RPMs with `mockchain` is cumbersome at best and fails at worst. There is no log output during compilation, and it does not try to order things at all, so even with `--recurse` things will fail to build because it's attempting to do things in the wrong order repeatedly. 
 4. There is no easy way to automate testing for upstream source updates.
 5. There is no easy way to download things like the NVIDIA driver which need a web crawler to download.
 6. It's hard to test building things quickly.

# A Solution

Create a tool that automates and improves all of this.

## Repository Layout

A repository should look something like this:

```
repo/
├── build
├── ffmpeg
│   ├── patches
│   │   └── 0001-enable-pic.patch
│   ├── sources
│   │   └── ffmpeg-2.8.6.tar.gz
│   ├── ffmpeg.spec
│   └── rpmbuild.yml
├── lame
│   ├── patches
│   ├── sources
│   │   └── lame-3.99.5.tar.xz
│   └── lame.spec
└── repobuild.yml
```

A few things you may have noticed:
 1. Each module's `sources` and `patches` directory is optional and doesn't have to be checked into version control. 
 1. Each module can optionally have a `rpmbuild.yml` configuration file for defining custom things like `--with` and which profiles are supported (e.g. `fedora-23`, `epel-7`, etc.). Many of these things can be also defined in the global `repobuild.yml` configuration file.

## repobuild.yml

Here's a sample `repobuild.yml` file detailing some of its capabilities:

```
---
# repository name for generated *.repo
name: Teekopolis
# description for generated *.repo
description: Such!
# the signing key for *.repo and the one to use when signing packages
gpgkey: DEADBEEF
# targets to build for
targets:
    # Build for Fedora 23 in x86_64 and i386
    - fedora-23-x86_64
    - fedora-23-i386
# where to ship the repository to
outputs:
    # upload to the S3 bucket referenced by the env variable S3_BUCKET
    - type: s3
      bucket: $S3_BUCKET
      layout: repo/$distro-$releasever
```

## rpmbuild.yml

```
---
with:
 - ffmpeg
 - lame
targets:
  # only build for fedora 23 64bit, ignore global settings
 - fedora-23-x86_64
```

## Idempotent SRPM Builds

In order to achieve idempotent SRPM builds, we do the following logic check before compiling a SRPM:

```
def should_build(pkg_info):
    # if there's no SRPM built, build it
    if not srpm_exists(pkg_info):
        return True

    srpm = get_srpm(pkg_info)

    # if the spec is newer than the SRPM
    if pkg_info.spec.mtime > srpm.mtime:
        return True

    # or one of the source files is newer than the SRPM
    if max(map(lambda s: s.mtime, pkg_info.sources)) > srpm.mtime:
        return True

    # or one of the patches is newer than the SRPM
    if max(map(lambda p: p.mtime, pkg_info.patches)) > srpm.mtime:
        return True

    # or the number of patches and sources is different than what the SRPM contains
    if len(srpm.non_spec_files) != (len(pkg_info.patches) + len(pkg_info.sources)):
        return True

    # otherwise don't rebuild
    return False
```

This will cause us to only rebuild SRPMs when _absolutely_ necessary.