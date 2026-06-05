# Introduction

The syntax used by Debrfs is below; we detail each section and key for easier understanding.

## 1. Syntax description

```yaml
YAML structure (high-level)

.
├── build
│   ├── rootfs
│   │   ├── output-dir
│   │   ├── archive-name
│   │   └── keyrings-dir
│   ├── distro
│   │   ├── name
│   │   ├── url
│   │   ├── suite
│   │   ├── arch
│   │   ├── gpg-key
│   │   ├── repo-key-url
│   │   ├── repo-key-sha256
│   │   ├── priority
│   │   └── components
│   ├── apt
│   │   ├── install-recommends
│   │   └── options
│   ├── compression
│   │   ├── tool
│   │   └── level
│   └── cleanup
│       └── keep-rootfs
└── packages
    ├── include
    └── exclude
```

## 1.1 Build configuration

🔹`build`

The `build` section defines the rootfs workspace, repository sources, APT behavior, archive compression, and cleanup behavior.

### 1.1.1 Rootfs workspace

🔹`rootfs`

The `rootfs` section defines where Debrfs writes the final archive and which keyring directory it should stage into the rootfs before APT runs.

| Key | Type | Description |
|---|---|---|
| `output-dir` | string | Where the final archive is written; empty means the current directory next to the YAML file. |
| `archive-name` | string | Base name for the resulting archive. Must be a basename without path separators, whitespace, or parent directory references. |
| `keyrings-dir` | string | Optional local directory, relative to the YAML file, that contains repository keyring files to copy into the rootfs before package index updates. |

`keyrings-dir` is useful when you already manage the keyrings yourself and want Debrfs to copy them into the chroot before the package lists are refreshed. The directory must exist and stay inside the YAML file directory.

### 1.1.2 Repository sources

🔹`distro`

The `distro` section is a list of repository entries. Each entry describes one repository that will be added to the rootfs.

Each repository entry must define:

- `name`
- `url`
- `suite`
- `arch`
- `gpg-key`
- `components`

Optional entry fields:

- `repo-key-url`
- `repo-key-sha256`
- `priority`

Repository values are intentionally token-safe: `url` must be a real HTTP, HTTPS, or FTP URL, `suite` must be a single release token, and each component must be a single token without whitespace or shell-sensitive characters.

`gpg-key` is the absolute keyring path inside the rootfs, for example `/usr/share/keyrings/vendor.gpg`. Debrfs stages the keyring there before `mmdebstrap` starts APT.

If `repo-key-url` is present, Debrfs downloads that URL, dearmors it with `gpg`, and stages the resulting keyring at `gpg-key`. `repo-key-sha256` is optional and, when present, verifies the downloaded armored key before dearmoring.

If `repo-key-url` is absent, Debrfs expects the matching keyring file to already exist inside `build.rootfs.keyrings-dir`.

`priority` writes an APT preferences entry inside the chroot. Debrfs pins that repository by hostname, so it is useful for preferring one mirror or snapshot host over another. Because the pin is host-based, every repository on the same host inherits the same priority behavior.

Example:

```yaml
build:
  distro:
    - name: debian-snapshot
      url: https://snapshot.debian.org/archive/debian/20240501T000000Z/
      suite: testing
      arch: amd64
      gpg-key: /usr/share/keyrings/debian-archive-keyring.gpg
      priority: 1001
      components: [main]
    - name: vendor-repo
      url: https://example.invalid/repo
      suite: stable
      arch: amd64
      gpg-key: /usr/share/keyrings/vendor.gpg
      repo-key-url: https://example.invalid/repo.gpg
      repo-key-sha256: 0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef
      components: [main]
```

Debrfs generates the corresponding `deb [signed-by=...]` source line internally and stages the key during the setup step.

### 1.1.3 APT behavior

🔹`apt`

`build.apt` exposes the APT behavior inside the chroot.

| Key | Type | Description |
|---|---|---|
| `install-recommends` | boolean | Controls whether APT installs recommended packages inside the rootfs. |
| `options` | list | Raw `apt` options passed through to `mmdebstrap` as repeated `--aptopt` entries. |

Useful examples include:

- `Acquire::Check-Valid-Until "true"` or `"false"` depending on your mirror strategy
- `Acquire::Languages "none"` to avoid translation downloads
- `APT::Sandbox::User "root"` when sandboxing gets in the way of a specific environment

### 1.1.4 Compression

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

### 1.1.5 Cleanup

🔹`cleanup`

`build.cleanup.keep-rootfs` controls whether the temporary rootfs directory stays on disk after the archive is created.

- `false`: remove the temporary rootfs directory after the archive is written
- `true`: preserve the temporary rootfs directory so you can inspect, debug, or reuse it

It does not affect the final tarball. It only controls the intermediate rootfs workspace used during the build.

## 1.2 Package selection

🔹`packages`

`packages` lists package names to add or exclude from the rootfs.

| Key | Type | Description |
|---|---|---|
| `include` | list | Adds packages to the base image. |
| `exclude` | list | Removes packages from the selected package set. |

Both keys accept YAML lists.

## 2. Validation

Debrfs expects these keys to be present and readable. It does not invent values for you.

[1]: https://manpages.debian.org/testing/mmdebstrap/mmdebstrap.1.en.html
