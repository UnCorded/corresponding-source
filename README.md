# UnCorded corresponding source

This repository publishes the source code of the open-source components that UnCorded ships in its
desktop app, server runtime and server environment, for components whose licenses (such as the GNU
GPL and LGPL) entitle you to it. UnCorded's own code is not published here.

Everything is in [Releases](https://github.com/UnCorded/corresponding-source/releases). Releases are
immutable: once published, their files never change.

- **Source index releases**, one per UnCorded release:
  - `for-v<version>`: the desktop app and the supervisor it installs
  - `for-runtime-<version>`: the server runtime, native archive or Docker image
  - `for-rootfs-<version>`: the server environment (WSL base)

  Each holds `source-index.json`, which names the exact files that release ships and, for each
  covered component, the source pack with its source.
- **Source packs**, tagged `pack-<id>` (or `pack-<id>-r2` up to `-r9` when a pack had to be
  published again). Each holds the source files, a `pack.json` with the size and SHA-256 of every
  file, and any rebuild or relink instructions.

Each UnCorded download names its own source index in its third-party notices.

The `runs/` folder is bookkeeping written by the release pipeline; it holds no source.
