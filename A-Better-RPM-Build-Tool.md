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

## Dependency Tree Package Builds

Before building any actual output RPMs, this tool will gather a dependency tree of all packages that this repository would build with their versions, epochs, etc. This data will then be assembled into a tree and then ultimately a set of what to build in what order.

HandBrake has a lot of dependencies on other libraries built by our repository, so it's a good example. HandBrake depends on a system FFMPEG (in our repository at least), and FFMPEG depends on a slew of other libraries built by this project:

```
handbrake:
    - lame
    - ffmpeg:
          - lame
          - mfx
          - fdk_aac
    - fdk_aac
```

By starting at the very bottom-most child of the list, we can ensure that things are built in the right order. To parse these dependencies, we need two things:

 1. For each spec file that will be built in our repository, we need a list of all packages which will be built from that spec file. For FFMPEG, this list is quite long, for example:

    ```
    ffmpeg
    ffmpeg-devel (virtual)
    ffmpeg-libs (virtual)
    libavcodec
    libavcodec-devel
    libavformat
    libavformat-devel
    ```

   After extracting this, we can know what version will be built by looking at the `Version`, `Release`, and `Epoch` tags if present.

 1. For each spec file that will be built, we need to extract all build requirements by grabbing all `BuildRequires` tags. 

Once we have these two sources of data, we can just grab the union of these two things for every package and determine each package that has inter-repository dependencies.

For example, `handbrake.spec` declares `BuildRequires: ffmpeg-devel` which is built by `ffmpeg.spec`. Now, `ffmpeg.spec` depends on `libmfx-devel`, which is provided by `libmfx.spec`. Since `libmfx.spec` doesn't have any dependencies on projects built within the repository, we can start by building that first. We can also see that `lame.spec` and `libfdk-aac.spec` can also be built as they are also leaves of the dependency tree. 

After determining order, we will do something similar to SRPMs above by comparing the mtime of source RPMs to actual RPMs, paired with version information. If an SRPM for a given version is newer than its output RPM, rebuild the RPM. Builds should always work as expected, even if the version number is not incremented by a developer. It's a bad idea to redistribute the same version of an RPM with different contents, but we're a build tool and we're going to build it if it changed.

If `libmfx.spec` has been updated, we will suggest rebuilding dependent packages, but we won't take that action for you. If, for instance, x265 has changed its shared library version number in a newer release, that's the packager's job to determine and fix. 