# NeoUserland — Userland for NeoDOS

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**NeoUserland** contains the Ring 3 userland of the
[NeoDOS](https://github.com/NeoDOS-Project/NeoDOS) operating system: the user
binaries (`.NXE`), shared libraries, resources and NXP package manifests.

In a NeoDOS checkout this repository is mounted at `userbin/` as a git
submodule. All userland crates resolve the kernel/syscall ABI and shared host
libraries through the parent checkout (`../../libneodos`, `../../libneoutil`,
etc.), so they are built from NeoDOS with
[NeoDev](https://github.com/NeoDOS-Project/NeoDev):

```bash
git clone --recurse-submodules https://github.com/NeoDOS-Project/NeoDOS.git
cd NeoDOS
neodev build --image
```

If you already cloned NeoDOS without submodules:

```bash
git submodule update --init --recursive
```

## Layout

- `<app>/` — one `.NXE` binary per directory with its `Cargo.toml`, sources,
  `resources/` and optional `neopkg.toml` NXP package manifest.
- `ui-kit/` — shared Rust UI library used by the graphical apps.
- `doomrs/` — DoomRS port (GPL-2.0-only, see its `LICENSE`).

## Versioning and rules

- Every functional change in a userland binary bumps that binary's version in
  its `Cargo.toml` (and NXP manifest when present), following the NeoDOS
  versioning rules in `AGENTS.md`.
- Graphical apps and new commands follow Ring 3 rules: no direct hardware or
  kernel access, only `libneodos` syscalls/NXL ABIs. No new Ring 0 shell
  commands.
- Keep code files at or below 800 lines and preserve the NT-style `/FLAG`
  command syntax.

## Submodule workflow

Changes to userland are developed and reviewed here. NeoDOS pins a specific
commit of this repository in `userbin/`; open a NeoDOS PR that updates the
submodule pointer when a new userland commit is ready (for ABI changes, do both
in the same coordinated release/PR).

## License

MIT for the repository; `doomrs/` is GPL-2.0-only as noted in its `LICENSE`.
DOOM is a trademark of ZeniMax/id Software.
