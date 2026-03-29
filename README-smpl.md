# micro (smplOS fork)

Fork of [micro-editor/micro](https://github.com/micro-editor/micro) with **dynamic config reloading** for live theme switching in smplOS.

## What's different

One commit on top of upstream (`config: hot-reload config files when changed on disk`), adding two files:

| File | Purpose |
|------|---------|
| `internal/config/watch.go` | Generic file watcher — polls a list of files once per second, calls a callback when mtime or path changes |
| `cmd/micro/micro.go` | Starts the watcher at init for three files: active colorscheme, `settings.json`, and `bindings.json` |

**That's it.** No other changes. The fork is fully compatible with upstream micro — same binary, same plugins, same config format. If upstream merges this feature, the fork becomes unnecessary.

### How it works

When `theme-set` runs in smplOS, it writes a new colorscheme file to `~/.config/micro/colorschemes/smplos.micro`. The watcher detects the mtime change and calls `config.InitColorscheme()` + `screen.Redraw()`, which reloads colors immediately in every running micro instance. Same mechanism for settings and keybindings.

## Syncing with upstream

```bash
git fetch origin
git rebase origin/master
# Resolve conflicts (if any) in the two patched files
git push fork config-watch --force-with-lease
```

Do this periodically (monthly or when upstream has something interesting).

## Building

```bash
make build          # produces ./micro binary
```

Requires Go 1.23+. See upstream [README.md](README.md) for full details.

## Releasing

Push a tag (`v2.x.y-smpl.N`) and the GitHub Actions release workflow builds cross-platform binaries automatically. The smplOS build system downloads the `linux64` tarball from the latest release.

## Upstream

- Repo: https://github.com/micro-editor/micro
- Rejected PR context: dynamic config reloading was submitted upstream but not accepted
- License: MIT (same as upstream)
