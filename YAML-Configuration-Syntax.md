# Introduction

The syntax used by Debrfs is below; we detail each section and key for easier understanding.

## 1. Syntax description

```yaml
YAML structure (high-level)

.
├── build
│   ├── rootfs
│   │   ├── output-dir
│   │   └── archive-name
│   ├── distro
│   │   ├── name
│   │   ├── url
│   │   ├── suite
│   │   ├── arch
│   │   └── components
│   ├── compression
│   │   ├── tool
│   │   └── level
│   └── cleanup
│       └── keep-rootfs
└── packages
```

Debrfs validates these values automatically, so the examples below focus on how to use the keys rather than on manual validation.

## 1.1 Build configuration

The `build` section defines the rootfs workspace, repository sources, archive compression, and cleanup behavior.

### 1.1.1 Rootfs workspace

The `rootfs` section defines where Debrfs writes the final archive.

| Key | Type | Description |
|---|---|---|
| `output-dir` | string | Where the final archive is written. If omitted, Debrfs uses the directory that contains the YAML file. |
| `archive-name` | string | Base name for the resulting archive. Must be a safe basename without path separators, whitespace, or parent directory references. |

#### 1.1.1 Example Rootfs Workspace

```yaml
build:
  rootfs:
    output-dir: build
    archive-name: minbase-example
```

This produces an archive such as `build/minbase-example-YYYY.MM.DD-HH.MM.tar.xz` and keeps the output in the `build` directory next to the YAML file.

### 1.1.2 Repository sources

The `distro` section is a list of repository entries. Debrfs uses the first repository in the list for Stage 0 bootstrapping, then uses the full repository list again during Stage 1 customization inside the rootfs.

Each repository entry must define:

- `name`
- `url`
- `suite`
- `arch`
- `components`

Repository values are intentionally token-safe: `url` must be a real HTTP, HTTPS, or FTP URL, `suite` must be a single release token, and each component must be a single token without whitespace or shell-sensitive characters.

#### 1.1.2 Example Repository Configuration

```yaml
build:
  distro:
    - name: debian-bootstrap
      url: https://deb.debian.org/debian/
      suite: stable
      arch: amd64
      components:
        - main
    - name: nitrux-custom
      url: https://example.invalid/repo/
      suite: stable
      arch: amd64
      components:
        - main
        - contrib
```

Debrfs uses `debian-bootstrap` for Stage 0, then switches to both repositories during Stage 1 so the rootfs can be customized from the configured sources.

### 1.1.3 Rootfs compression

`build.compression` controls how the final archive is compressed.

| Key | Type | Description |
|---|---|---|
| `tool` | string | Compression tool used for the final archive. Supported: `xz`, `gzip`, `bzip2`, `zstd`. |
| `level` | string | Compression strength passed to the selected compressor. |

#### 1.1.3 Example Compression Settings

```yaml
build:
  compression:
    tool: xz
    level: 6
```

Use compression level as a tradeoff:

- lower values: faster, larger archives
- higher values: slower, smaller archives

Practical starting points:

- `gzip`: `1` for speed, `6` for balance
- `xz`: `6` to `9` for smaller archives, slower compression
- `zstd`: `3` to `10` for a balanced default

Debrfs does not enforce a single best level because the right choice depends on whether you care more about build speed or archive size.

### 1.1.4 Workspcae cleanup

`build.cleanup.keep-rootfs` controls whether the temporary rootfs directory stays on disk after the archive is created.

- `false`: remove the temporary rootfs directory after the archive is written
- `true`: preserve the temporary rootfs directory so you can inspect, debug, or reuse it

#### 1.1.4 Example Cleanup Settings

```yaml
build:
  cleanup:
    keep-rootfs: false
```

It does not affect the final tarball. It only controls the intermediate rootfs workspace used during the build.

## 1.2 Package selection

`packages` is a plain list of package names that Debrfs installs during Stage 1, after the rootfs has been bootstrapped.

#### 1.2 Example Package Selection

```yaml
packages:
  - curl
  - git
  - zstd
```

Debrfs installs the packages listed here inside the bootstrapped rootfs during Stage 1.
