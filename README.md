# About

A convenience script to install (and update to) the [nightly version](https://github.com/ghostty-org/ghostty/releases/tag/tip) of [ghostty](https://ghostty.org/)

# Usage

Install or update ghostty:

```bash
task install
```

Uninstall ghostty:

```bash
task uninstall
```

# Requirements

- [Task](https://taskfile.dev/)
- The [Zig](https://ziglang.org/) version that is [currently used by ghostty](https://ghostty.org/docs/install/build)
    - Note: zig is not stable, so your version must match the version ghostty is currently using!

## Mac

The script is not tested on mac, but it should work if you have [wget](https://formulae.brew.sh/formula/wget) installed.
