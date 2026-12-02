# dblt

**dblt** (short for debloat) is a simple, POSIX-compliant shell script for
debloating Android devices via `adb`. It lets you remove preinstalled apps in
bulk, restore them, or interactively pick packages to manage — all from the
command line.
![](./demo/dblt-demo.webp)

## Features

- **Debloat** – remove/restore apps listed in one or more `.txt` package lists
                stored in `./lists`
- **Interactive** – pick packages with [fzf](https://github.com/junegunn/fzf)
                    to install or remove
- **List** – view all installed and uninstalled packages on the device
- **Logging** – actions are logged to `~/.cache/dblt` with timestamps

---

### Requirements

- POSIX-compliant shell
- adb (Android Debug Bridge)
- fzf
- Device must have USB debugging enabled.

## Setup Guide

```bash
git clone https://codeberg.org/oceanicc/dblt
cd dblt
./dblt d
```

## Usage

```bash
./dblt [-v] [command]
```

---

### Commands

| Command | Description |
|---|---|
| `-v` | Show skipped packages too (must come first, e.g. `dblt -v d`) |
| `d`, `-d`, `debloat` | Debloat device using selected `.txt` package lists |
| `r`, `-r`, `restore` | Restore device using selected `.txt` package lists |
| `i`, `-i`, `install` | Interactively install packages |
| `rm`, `-rm`, `remove` | Interactively remove packages |
| `l`, `-l`, `list` | List all installed and uninstalled packages |
| `h`, `-h`, `help` | Display help message |

## Root

If the device has `su`, removal runs through it, so system apps that fail with
"only root can delete system app" can be removed too. Removal is still per-user
(`pm uninstall -k --user 0`), so data is kept and `restore`/`install` brings
the package back. Without root, the script behaves as before. Ensure root access
is given to `shell` via Magisk/KernelSU

## Logs

Every run writes `~/.cache/dblt/<timestamp>.log`. Each line is
`[time] LEVEL package message`, so `grep ERROR`, `grep WARNING` or `grep SKIP`
on the log gets you failures and skips.

`~/.cache/dblt/latest.log` always points at the most recent run. To open it as
`$EDITOR $DBLT_LOG`, add this to your shell rc:

```bash
export DBLT_LOG=${XDG_CACHE_HOME:-$HOME/.cache}/dblt/latest.log
```

## Package Lists

dblt expects one or more `.txt` files in the `./lists` directory for debloating.
Each file should contain package names (one per line).
Lines may contain comments using `#`. Both full-line comments and inline
comments are supported.

Example `google.txt`:
```
# google.txt
com.android.chrome          # google chrome
com.google.android.youtube  # youtube
```

---

## Credits

This project’s design and code style were inspired by the
[KISS package manager](https://codeberg.org/kiss-community/kiss).

## License

[MIT](https://mit-license.org/)
