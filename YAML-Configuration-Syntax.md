# Introduction

The syntax used by Debrfs is below; we detail each section and key for easier understanding.

## 1. Syntax description

```yaml
YAML structure (high-level)

.
├── build
│   ├── rootfs
│   │   ├── output_dir
│   │   └── archive_name
│   ├── distribution
│   │   ├── variant
│   │   ├── mode
│   │   ├── suite
│   │   ├── repositories
│   │   │   ├── url
│   │   │   ├── signed_by
│   │   │   ├── key
│   │   │   │   └── source
│   │   │   └── components
│   │   ├── components
│   │   └── architectures
│   ├── apt
│   │   ├── install_recommends
│   │   └── options
│   ├── dpkg
│   │   └── options
│   ├── hooks
│   │   ├── trusted
│   │   ├── allow_inline
│   │   ├── directory
│   │   ├── setup
│   │   ├── essential
│   │   └── customize
│   ├── compression
│   │   ├── tool
│   │   └── level
│   └── cleanup
│       └── keep_rootfs
└── packages
    ├── include
    └── exclude
```

## 1.1 Build configuration

🔹`build`

The `build` section defines the rootfs workspace, Debian source definition, package policy, custom hooks, archive compression, and cleanup behavior.

### 1.1.1 Rootfs workspace

🔹`rootfs`

The `rootfs` section defines where Debrfs assembles the temporary filesystem and where it writes the final archive.

| Key | Type | Description |
|---|---|---|
| `output_dir` | string | Where the final archive is written; empty means current directory. |
| `archive_name` | string | Base name for the resulting archive. Must be a basename without path separators, whitespace, or parent directory references. |

### 1.1.2 Debian source definition

🔹`distribution`

The `distribution` section tells `mmdebstrap` what kind of rootfs to assemble and how to do it.

#### 1.1.2.1 Variant

`variant` selects the base package set.

Official `mmdebstrap` variant names include:

- `extract`
- `custom`
- `essential`
- `apt`
- `required`
- `minbase`
- `buildd`
- `important`
- `debootstrap`
- `standard`
- `-`

`minbase` is the small minimal rootfs most people use as a starting point. `buildd` is a minimal base plus `build-essential`. The other variants cover progressively larger package sets. This concept is from `mmdebstrap`, not a Debrfs invention. [1]

#### 1.1.2.2 Mode

`mode` controls how `mmdebstrap` gets permission to create a rootfs.

Supported values are:

- `sudo`
- `root`
- `unshare`
- `fakeroot`
- `fakechroot`
- `chrootless`

`unshare` is the normal unprivileged path when user namespaces are configured. `root` or `sudo` behave like the traditional rootful path. `chrootless` is a specialized mode that runs package installation outside the target chroot and should only be used when you know the package set supports it. `auto` is intentionally not exposed by Debrfs. Hence, the configuration always states the execution model directly. [1]

#### 1.1.2.3 Repositories

`repositories` is a list of structured repository entries.

Each entry has at least:

- `url`

Optional entry fields:

- `signed_by`
- `key`
- `priority`
- `components`

Debian snapshots are supported by using a snapshot archive URL in `url`, for example, `https://snapshot.debian.org/archive/debian/20240501T000000Z/`.

Repository values are intentionally token-safe: `url` must be a real HTTP, HTTPS, or FTP URL, `suite` must be a single release token, and each component must be a single token without whitespace or shell-sensitive characters.

`priority` writes an apt preferences entry inside the chroot. Debrfs pins that repository by hostname, so it is useful for preferring one mirror or snapshot host over another. Because the pin is host-based, every repository on the same host inherits the same priority behavior.

Example:

```yaml
repositories:
  - url: http://snapshot.debian.org/archive/debian/20240501T000000Z/
    priority: 1001
    components: [main]
  - url: https://example.invalid/repo
    signed_by: /usr/share/keyrings/vendor.gpg
    key:
      source: https://example.invalid/repo.gpg
      sha256: REPLACE_WITH_SHA256
    components: [main]
```

`signed_by` names the keyring file that apt should trust inside the chroot. `key.source` tells Debrfs where to fetch or copy that key from before `mmdebstrap` starts `apt`. If `key.source` is a URL, it must use `http`, `https`, or `ftp`, and `key.sha256` is required to verify the downloaded key before it is staged into the chroot. Local key paths must be relative to the YAML file directory.

Thus, it keeps the repository URL, key location, and key source separate, which is easier to read than embedding apt syntax directly into the configuration.

If `signed_by` is present, Debrfs generates the corresponding apt source line internally and stages the key during the setup step. If it is absent, Debrfs normally passes the repository URL through. [1]

If you need a raw deb822 sources file, `mmdebstrap` can consume one directly, but Debrfs keeps the common repository+key workflow structured rather than making deb822 the primary configuration format. [1]

#### 1.1.2.4 Architecture

`architectures` is a list of Debian architecture strings.

Debrfs intentionally supports only:

- `amd64`
- `arm64`

The first entry is the native architecture of the rootfs; the optional second entry becomes a foreign `dpkg` architecture.

#### 1.1.2.5 Components

`components` is a list of archive components used for URI-based mirrors.

Common values are:

- `main`
- `contrib`
- `non-free`
- `non-free-firmware`

`main` is the usual default for free software only. Add the others only when your package set actually needs them. [1]

#### 1.1.2.6 Suite

`suite` is the Debian release name or track, such as `stable`, `testing`, or a codename like `trixie`.

### 1.1.3 APT behavior

🔹`apt`

`build.apt` exposes the APT behavior inside the chroot.

| Key | Type | Description |
|---|---|---|
| `install_recommends` | boolean | Controls whether APT installs recommended packages inside the rootfs. |
| `options` | list | Raw `apt` options passed through to `mmdebstrap` as repeated `--aptopt` entries. |

Useful examples include:

- `Acquire::Check-Valid-Until "true"` or `"false"` depending on your mirror strategy
- `Acquire::Languages "none"` to avoid translation downloads
- `APT::Sandbox::User "root"` when sandboxing gets in the way of a specific environment

### 1.1.4 DPKG behavior

🔹`dpkg`

`build.dpkg.options` is a list of raw `dpkg` options passed through to `mmdebstrap` as repeated `--dpkgopt` entries. 

This section is where you trim files you do not want in a custom rootfs, such as docs, locales, or man pages.

Common examples:

- `path-exclude=/usr/share/man/*`
- `path-include=/usr/share/man/man[1-9]/*`
- `path-exclude=/usr/share/locale/*`
- `path-include=/usr/share/locale/locale.alias`
- `path-exclude=/usr/share/doc/*`
- `path-include=/usr/share/doc/*/copyright`
- `path-include=/usr/share/doc/*/changelog.Debian.*`

### 1.1.5 Hooks

🔹`hooks`

`build.hooks` is where you put custom changes that should happen during rootfs creation.

| Key | Type | Description |
|---|---|---|
| `trusted` | boolean | Explicit trust gate for hook execution. Set it to true only for trusted YAML. |
| `allow_inline` | boolean | Second explicit opt-in for inline hook commands. |
| `directory` | string | Points to a local folder of executable hook scripts. The path must be relative to the YAML file directory. |
| `setup` | list | One-off hook commands run during setup. |
| `essential` | list | One-off hook commands run after the package manager installs essential packages. |
| `customize` | list | One-off hook commands run near the end of the build. |

`mmdebstrap` will run files whose names start with stage prefixes such as `setup`, `extract`, `essential`, or `customize`. Which is a good fit when you have a reusable hook set you want to keep under version control. [1]

Debrfs requires `build.hooks.trusted: true` whenever hooks are enabled, and `build.hooks.allow_inline: true` when you want inline hook commands, so the trust boundary stays explicit in the YAML. [1]

Hook directories are local filesystem paths only and must remain within the YAML file directory. Debrfs rejects any scheme-like value, such as a URL or any path that escapes that directory. [1]

Use these lists when you only need a small amount of custom logic, such as:

- adding files to the chroot before package installation
- setting hostname or hostname-like files
- removing host-specific artifacts for reproducibility

Use `setup` for early chroot preparation.
Use `essential` for actions after the essential packages are installed.
Use `customize` for final tweaks before cleanup.
Use `directory` when you want a reusable hook library.

### 1.1.6 Compression

🔹`compression`

`build.compression` controls how the final archive is compressed.

| Key | Type | Description |
|---|---|---|
| `tool` | string | Compression tool used for the final archive. |
| `level` | string | Compression strength passed to the selected compressor. |

Supported tools are:

- `xz`
- `gzip`
- `bzip2`
- `zstd`

GNU tar supports all of those compression formats. [1]

Use compression level as a tradeoff:

- lower values: faster, larger archives
- higher values: slower, smaller archives

Practical starting points:

- `gzip`: `1` for speed, `6` for balance
- `xz`: `6` to `9` for smaller archives, slower compression
- `zstd`: `3` to `10` for a balanced default

Debrfs does not enforce a single best level because the right choice depends on whether you care more about build speed or archive size.

### 1.1.7 Cleanup

🔹`cleanup`

`build.cleanup.keep_rootfs` controls whether the temporary rootfs directory stays on disk after the archive is created.

- `false`: remove the temporary rootfs directory after the archive is written
- `true`: preserve the temporary rootfs directory so you can inspect, debug, or reuse it

It does not affect the final tarball. It only controls the intermediate rootfs workspace used during the build.

## 1.2 Package selection

🔹`packages`

`packages` lists package names to add or exclude from the rootfs.

| Key | Type | Description |
|---|---|---|
| `include` | list | Adds packages to the base image. |
| `exclude` | list | Removes packages from the selected `mmdebstrap` variant. |

Both keys accept YAML lists.

## 2. Validation

Debrfs expects these keys to be present and readable. It does not invent values for you.

[1]: https://manpages.debian.org/testing/mmdebstrap/mmdebstrap.1.en.html
