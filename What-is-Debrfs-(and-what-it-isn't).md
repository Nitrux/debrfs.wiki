# Overview

Debrfs is a lightweight command-line tool for creating Debian rootfs tarballs from a declarative YAML configuration file. It uses `mmdebstrap` to assemble the filesystem, then packages the result into a compressed archive that you can inspect, move, or reuse.

Debrfs is meant for people who want a reproducible, readable way to build a custom rootfs without hand-writing shell glue for every build.

## 1. Key Features

* Builds Debian rootfs archives from a single YAML configuration file.
* Uses `mmdebstrap` rather than `debootstrap`.
* Supports structured repository entries, including repository keys fetched from a separate source.
* Supports `amd64` and `arm64` only, so the supported target space stays intentionally small.
* Exposes the `mmdebstrap` knobs that matter most for custom rootfs work, including variant, mode, repositories, components, hooks, APT options, `dpkg` options, compression, and cleanup.
* Produces compressed tar archives that can be moved, extracted, or reused in other build steps.
* Can keep the temporary rootfs directory when you want to inspect or debug the build output.

## 2. What is Debrfs?

- **A declarative Debian rootfs builder** that turns a YAML configuration file into a reproducible filesystem tree and archive.

  * The configuration describes the build inputs and build behavior directly instead of relying on shell scripts to assemble the rootfs.
  * Repository definitions can include separate key sources, so Debrfs can fetch and stage trust material before `apt` runs.

- **A `mmdebstrap`-based rootfs tool** that focuses on the parts of Debian bootstrap that are useful for custom images.

  * You can choose the variant, mode, repository list, package selection, and cleanup behavior in one place.
  * You can add hooks for repeatable changes without turning the whole build into a shell script.

## 3. What isn't Debrfs?

- **A general-purpose package manager**. Debrfs does not replace APT or `dpkg`; it uses them to assemble a rootfs and then stops.

  * It does not maintain a long-lived system package database.
  * It does not manage installed applications on your host system.

- **A full distro generator**. Debrfs is designed for custom Debian rootfs creation, not for creating a full desktop distribution stack, installer image.

- **Not a container, runtime, VM hypervisor, Live USB creator, Linux distro, desktop environment, emulator, abstraction layer, or—for the record—proprietary software.**

> [!NOTE]
> We don't know why anyone would think that, but you can never know, so let's clarify.
