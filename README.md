# claude-desktop-archinstall

Installs [Claude Desktop](https://claude.ai) on Arch Linux from Anthropic's
official `.deb`, verified against Anthropic's signing key. Rootless, lives in
`~/Apps/claude-desktop`, Cowork included.

Unofficial; not affiliated with Anthropic. Fork of
[vcostin/claude-desktop-archinstall](https://github.com/vcostin/claude-desktop-archinstall).

## Install / update

```sh
curl -fsSL https://raw.githubusercontent.com/sperm/claude-desktop-archinstall/main/install.sh | bash
```

Later updates: `~/Apps/claude-desktop/install.sh`. There's no auto-update.

```
./install.sh              # install or update
./install.sh --force      # reinstall even if current
./install.sh --no-cowork  # skip the QEMU/virtiofsd setup (no sudo)
./install.sh --dir PATH   # install dir (default ~/Apps/claude-desktop)
./install.sh --name ID    # install id, for a second install side by side
./install.sh --deb FILE   # use a local .deb (not signature-checked)
./install.sh --check      # verify the repo signature only
```

Uninstall: `~/Apps/claude-desktop/uninstall.sh` keeps your data; add `--purge` to also delete
`~/.config/Claude` and your flags file.

## Requirements

Arch or Arch-based, x86_64 or aarch64, with `curl`, `bsdtar`, `binutils`, `xz`,
`gpg`. `sudo` is only used for Cowork, and only if something is missing.

## Keyring and custom flags

On desktops Electron doesn't recognise (Hyprland, Sway, i3, …) `launch.sh` adds
`--password-store=gnome-libsecret` when a Secret Service is running, so your
sign-in is kept in the keyring.

`launch.sh` is rewritten on every update. Put your own flags, one per line, in
`~/.config/claude-desktop-flags.conf`. A `--password-store=…` there overrides
the default.

## Menu entry

The app writes its own `com.anthropic.Claude.desktop`, which launchers like
rofi hide when `~/.local/bin` isn't on their PATH. The installer removes it and
installs `claude-desktop.desktop` with absolute paths instead.

## Cowork

Cowork's VM check looks at Debian paths, so the installer adds `qemu-system-x86`
and `edk2-ovmf` and two symlinks:

| Link | Target |
| --- | --- |
| `/usr/share/OVMF/OVMF_CODE_4M.fd` | `/usr/share/edk2/x64/OVMF_CODE.4m.fd` |
| `/usr/bin/virtiofsd` | `~/Apps/claude-desktop/resources/virtiofsd` |

## Verification

The script pins Anthropic's signing key
(`31DD DE24 DDFA B679 F42D 7BD2 BAA9 29FF 1A7E CACE`) and aborts unless the
chain checks out:

```
pinned key → InRelease, or Release + Release.gpg → SHA256(Packages) → SHA256(.deb)
```

Check the embedded key yourself:

```sh
sed -n '/BEGIN PGP PUBLIC KEY BLOCK/,/END PGP PUBLIC KEY BLOCK/p' install.sh | gpg --show-keys
```

Key rotation: [`KEY-ROTATION.md`](KEY-ROTATION.md).

## Layout

```
~/Apps/claude-desktop/                              # the app, launch.sh, install.sh, uninstall.sh
~/.local/bin/claude-desktop                         # → launch.sh
~/.local/share/applications/claude-desktop.desktop  # menu entry
~/.config/claude-desktop-flags.conf                 # your flags (optional)
```

If `claude-desktop` isn't found in an already-open shell, run `rehash` (zsh)
or `hash -r` (bash).

## License

[MIT](LICENSE) © Vadim Costin
