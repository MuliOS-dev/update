<div align="center">

# MUpdate's Profile updating repository

**The update utility for MuliOS (Arch edition).**

[![MuliOS](https://img.shields.io/badge/GitHub-MuliOS-181717?style=flat&logo=github&logoColor=white)](https://github.com/MuliOS-dev)
[![MuliOS-Arch](https://img.shields.io/badge/Repo-MuliOS--Arch-1793D1?style=flat&logo=archlinux&logoColor=white)](https://github.com/MuliOS-dev/MuliOS-Arch)
[![Support](https://img.shields.io/badge/Support-5865F2?style=flat&logo=discord&logoColor=white)](https://discord.gg/3FzUdGbWMf)

Since **MuliOS A26.07.02S**, MuliOS updates itself over GitHub, with no new ISO needed.<br>
MUpdate compares the [MuliOS-Arch](https://github.com/MuliOS-dev/MuliOS-Arch) repository with your installed system and merges only what changed.<br>
This repository hosts the **profile packages** (kernel and software) that `mupdate profile` installs and also a up-to-date mupdate release as a backup issue if your installed mupdate fails.

**Current version: a1.0.6**

---

## How Updates Work

**Compare** → **Verify** → **Back up** → **Merge**

| Safeguard | Details |
| --- | --- |
| **Only changes are downloaded** | Files are compared by Git blob SHA against `profile/airootfs` |
| **Everything is verified** | Files that fail verification are skipped, unless you use `--force` |
| **Automatic backups** | Overwritten files are saved as ZIPs in `/var/lib/mupdate/backups/` |
| **Nothing is deleted** | MUpdate only adds and replaces files |
| **Machine state is protected** | Users, passwords, hostname, `fstab`, SSH keys, `/var`, `/home`, `/root`, `/boot` and `/efi` are never touched |
| **Self-updating** | If MUpdate itself changed, it updates last and restarts |

MUpdate also keeps the pinned ROUNDED KDE theme in sync.

---

## Commands

| Command | Description |
| --- | --- |
| `sudo mupdate update` | Merge changed system files (alias: `sync`) |
| `sudo mupdate update beta` | Same, from the `beta` branch. Canary builds only (version ending in `C`) |
| `sudo mupdate profile` | Choose and install a profile from this repository |
| `mupdate status` | Show the last synced version, tree and time |

**Options:** `--dry-run` (change nothing) · `--safe` / `-s` (list changes only) · `--force` / `-f` (install files that fail verification) · `-y` · `--version` · `--help`

---

## Profiles

Profiles live in `profiles/<name>/` in this repository. Only a ZIP placed directly in a profile folder is offered; nested folders such as `old/` are ignored.

MUpdate verifies the ZIP against its Git blob SHA and tests it before installing. Each profile ZIP must contain:

`sh/install.sh` · `sh/packages.sh` · Arch package files (`*.pkg.tar.zst`, `.xz` or `.gz`)

Install order: **`install.sh`** (kernel headers first, then the image) → **`packages.sh`**. Reboot afterwards if a new kernel was installed.

---

## Manual Updates

1. Open `profiles/` and pick a profile used on your hardware. Check your running kernel with `uname -r`.
2. Download the latest ZIP and extract it.
3. Run `./sh/install.sh`, then `./sh/packages.sh`.

You cannot jump directly from one profile to another. Always return to the **generic kernel** in between.

*Updates may occasionally cause problems, which is why the generic kernel is kept as a fallback.*

---

## Requirements

An Arch-based MuliOS install (A26.07.02S or later), root access, and `curl`, `jq`, `git`, `zip` and `unzip`. MUpdate checks `/etc/os-release` and refuses to run elsewhere.

A graphical front end, **MUpdate UI**, is available for users who prefer not to use the terminal.

---

## Contributing

Contributions are welcome. Keep changes compatible with the MuliOS update infrastructure and test update behavior before submitting.

## License

[GPL-3.0](LICENSE) · Support: [Discord](https://discord.gg/3FzUdGbWMf)

---

**MUpdate** · part of [MuliOS](https://github.com/MuliOS-dev)

</div>
