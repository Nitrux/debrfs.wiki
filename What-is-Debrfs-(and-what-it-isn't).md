# Overview

Debrfs is a lightweight command-line tool for creating Debian rootfs tarballs from a declarative YAML configuration file. It uses `debootstrap` for Stage 0, then applies staged customization inside the bootstrapped rootfs before packaging the result into a compressed archive that you can inspect, move, or reuse.

We intended Debrfs for people who want a reproducible, readable way to build a custom rootfs without hand-writing shell glue for every build.

## 1. Key Features

* Builds Debian rootfs archives from a single YAML configuration file.
* Uses `debootstrap` for the initial rootfs and Debian tooling inside the rootfs for later customization.
* Supports structured repository entries.
* Supports `amd64` and `arm64` only, so the supported target space stays intentionally small.
* Exposes repository selection, package lists, compression, and cleanup only.
* Produces compressed tar archives that can be moved, extracted, or reused in other build steps.
* Can keep the temporary rootfs directory when you want to inspect or debug the build output.

## 2. What is Debrfs?

- **A declarative Debian rootfs builder** that turns a YAML configuration file into a reproducible filesystem tree and archive.

  * The configuration describes the build inputs and build behavior directly instead of relying on shell scripts to assemble the rootfs.
  * Stage 0 bootstraps the base filesystem, and Stage 1 begins the rootfs customization flow inside that filesystem.

- **A staged rootfs builder** that keeps the workflow readable and leaves room for later stages.

  * You can choose the repository list, package selection, compression, and cleanup behavior in one place.
  * Additional stages can extend the customization flow without turning the whole build back into shell glue.

## 3. What isn't Debrfs?

- **Not a container, runtime, VM hypervisor, Live USB creator, Linux distro, desktop environment, emulator, abstraction layer, or—for the record—proprietary software.**

> [!NOTE]
> We don't know why anyone would think that, but you can never know, so let's clarify.
