# dropbox-linux-aarch64

Install Dropbox's unpublished aarch64 Linux client for the current user.

Dropbox does not support ARM Linux, and it does not publish this build. The download URL `https://www.dropbox.com/download?plat=lnx.aarch64` still serves a native daemon. This repository automates installing that daemon the way it was installed on an Arch Linux aarch64 machine: per user, no root, with a systemd user service.

This is not a Dropbox product. The daemon can break, disappear, or replace itself on an update.

## What it does

`install` downloads the current tarball, verifies it with Dropbox's published Linux signing key, and extracts it to `~/.dropbox-dist`. It downloads Dropbox's `dropbox.py` controller, applies `share/dropbox.py-aarch64.patch` so `aarch64` requests `lnx.aarch64`, and installs that controller at `~/.local/bin/dropbox`. It enables and starts `dropbox.service` for this user.

The synced folder is the daemon's default, `~/Dropbox`. This tool does not choose another path. Linking the account is manual: if the daemon is not linked yet, `install` and `status` print the link URL.

`uninstall` removes the user service, the controller, and `~/.dropbox-dist`. It leaves `~/Dropbox` and `~/.dropbox` alone, so files and the account link stay. It only removes a service or controller that this tool installed.

`status` reports the user service and, when the daemon is running, the controller's status.

## Requirements

- aarch64
- a logged-in systemd user session (`XDG_RUNTIME_DIR` set)
- `curl`, `gpg`, `tar`, `patch`, `python3`, and `systemd`

No root. `pacman` is not required. If it is on `PATH`, `install` uses `pacman -Q dropbox` to refuse a distro Dropbox package, which on aarch64 is the x86_64 client under emulation. Without `pacman`, that check is skipped.

`~/.local/bin` should be on `PATH` if you want to run `dropbox` directly. `status` calls the controller by its full path.

## Use

```bash
git clone https://github.com/ccidral/dropbox-linux-aarch64.git
cd dropbox-linux-aarch64
./dropbox-linux-aarch64 install
./dropbox-linux-aarch64 status
./dropbox-linux-aarch64 uninstall
```

`install` aborts if `~/.dropbox-dist` already exists, if `~/.local/bin/dropbox` or the user `dropbox.service` came from somewhere else, or if the distro package is installed. `install --force` replaces the daemon tree, the controller, and the user service. It does not unlink the account and it does not delete `~/Dropbox` or `~/.dropbox`.

## Updater

The aarch64 build still carries an x86_64 build identity. There is no supported switch to stop the daemon from updating itself. A later self-update may replace `~/.dropbox-dist` with a build this machine cannot run. The patch only affects the controller's `dropbox update` command, which will request `lnx.aarch64`. It does not control the daemon's own updater.

## Signature

The tarball signature is checked against `share/dropbox-linux-public-key.asc`, the Dropbox Automatic Signing Key published in nautilus-dropbox:

`1C61 A265 6FB5 7B7E 4DE0  F4C1 FC91 8B33 5044 912E`

The key is pinned in this repository. The check does not depend on the web of trust.

## License

The scripts and this document are MIT. See `LICENSE`.

`share/dropbox.py-aarch64.patch` is a change to Dropbox's `dropbox.py`, which is GPL-3.0-or-later as part of [nautilus-dropbox](https://github.com/dropbox/nautilus-dropbox). That patch is therefore GPL-3.0-or-later. The proprietary daemon is not included; it is downloaded at install time.
