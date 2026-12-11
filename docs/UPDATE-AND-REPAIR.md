# Update & Repair

One button that brings a Normie Linux machine fully up to date and fixes missing pieces.
Status: **version 0.** It exists and its logic is tested with simulated hardware, but it has
not yet run on a real installed system or a real NVIDIA card. See "Not yet verified" below.

## What the button does

| # | Step | How |
|---|---|---|
| 1 | Check the internet connection | `curl` to fedoraproject.org; stops cleanly if offline |
| 2 | Set up software sources | Runs `normie-sources` (see below): Flathub, RPM Fusion free and nonfree, tainted, AppStream data |
| 3 | Add missing compatibility libraries | Downloads `dist/normie-deps.list` from GitHub (names only) and installs what is missing |
| 4 | Update the system | `dnf upgrade --refresh -y` |
| 5 | Update apps | Makes sure Flathub is configured, then `flatpak update` |
| 6 | Firmware | **Off by default.** With `FIRMWARE="yes"` in `update.conf`: `fwupdmgr` update, only while plugged in |
| 7 | Graphics drivers | `normie-gpu apply` (see below) |
| 8 | Finish | Asks for a restart if a new Linux kernel was installed |

### Why firmware is off by default, and why not everything updates blindly

The goal is to keep everything current. Every update type except firmware can be undone by
restoring a snapshot, so those are on. A firmware update cannot be undone that way, and a failure
(power loss mid-flash, a bad update) can leave a device unusable. So firmware is opt-in until the
snapshot and restore feature exists, and even then it only runs on AC power. Fedora release
upgrades (45 to 46) are a separate, confirmed step for the same reason. The button does **not**
yet take snapshots; that is the most important missing piece (ROADMAP M4).

What "repair" means today, honestly: it re-adds any missing package from the dependency list,
re-adds the software sources, and rebuilds the NVIDIA driver. It does not yet verify or repair
damaged system files.

### The app store: Flathub, RPM Fusion and experimental apps

KDE's software center (Discover) only shows what its configured sources offer. Fedora KDE ships with
very little enabled. `normie-sources.service` runs at boot (retrying at each start until it works once;
the button runs the same script) and sets up:

| Source | What it adds to Discover | How |
|---|---|---|
| Flathub | Chrome, Steam, Discord, VLC and most popular apps (Flatpak) | `flatpak remote-add` |
| Flathub Beta | Experimental apps, as a separate lower-priority source (optional, `FLATHUB_BETA`) | `flatpak remote-add --prio=0` |
| Fedora third-party repositories | Google Chrome, plus RPM Fusion's Steam and NVIDIA repositories (disabled by default upstream) | `fedora-third-party enable`, only if nobody has chosen yet; Fedora's `fedora-appstream-metadata` lists the apps |
| RPM Fusion free + nonfree | Codecs, NVIDIA drivers, Steam, extra software (RPM) | RPM Fusion's official release packages |
| RPM Fusion "tainted" | Software with legal restrictions in some countries (for example DVD playback) | `rpmfusion-*-release-tainted` |
| RPM Fusion AppStream data | Makes the RPM Fusion packages above actually appear in Discover's search | `rpmfusion-*-appstream-data` |

Fedora's GNOME edition shows Chrome in its software center through its optional "third-party
repositories" setting; KDE has no equivalent turned on, which is why Chrome was missing.

### The reminder

`normie-remind.timer` (a per-user timer) checks once a day. If Update & Repair has not run for
`REMIND_DAYS` days (default 14) it shows a notification with an **Update now** button, at most once every
3 days. It also checks whether the project's dependency list has changed since Update & Repair last applied
it and, if so, announces "Compatibility fixes are available" once per new version. A successful full run
writes `/var/lib/normie/last-update`; applying the list writes `/var/lib/normie/deps-applied`. The reminder
never changes the system. How fixes reach users: `ROLLING-OUT-FIXES.md`.

## "Pull changes from GitHub": how, and what it deliberately does not do

`dist/normie-deps.list` in this repository is a plain list of package names, generated from
the XML by `tools/export-deps.py`. When `DEPS_LIST_URL` in `update.conf` points at its raw
GitHub address, the button installs anything on the list that is missing. So **adding a
dependency to the repo reaches every machine the next time its owner presses the button**,
with no new ISO.

It does **not** download and run scripts from GitHub. A root-level script fetched from a
website is a remote-control channel: if the GitHub account or the connection were ever
compromised, every user's computer would be compromised with it. Instead:

- Only **names** are read. Each must start with a letter or digit (so it can never act as a
  command option) and contain only name characters; anything else is ignored. HTTPS only.
  The tests include malicious lists (`--installroot=...`, shell fragments) to prove this.
- Names install from the repositories already configured, never from an address in the file.
- Updates to the tools themselves (the scripts) ship as the RPM `normie-tools` from our own
  signed repository (Milestone 3), not from raw GitHub.

Set the address once the repository exists, in `packaging/normie-tools/files/etc/normie/update.conf`.

## NVIDIA

Drivers come from RPM Fusion's nonfree repository (not bundled in the ISO, which also avoids
redistribution questions). `normie-gpu` reads the card's chip name and picks:

| Card generation | Examples | Driver |
|---|---|---|
| Turing and newer | RTX 20/30/40/50, GTX 16 | current: `akmod-nvidia` |
| Maxwell, Pascal, Volta | GTX 750 to 10-series, GTX 900, Titan V | legacy: `akmod-nvidia-580xx` |
| Fermi, Kepler and older | GTX 400/500, 600/700 | **nothing**: stays on the open-source nouveau driver. The old proprietary drivers are Xorg-only and Fedora KDE is Wayland-first |
| Unknown | very new or unrecognized | **nothing**, unless the PCI id is 0x1E00 or higher (Turing or newer) |

Rules it follows: unknown hardware means do nothing; a driver is only swapped (with
`--allowerasing`) when the installed branch does not match the card; the Secure Boot signing
key is created **before** modules are built so they are signed; if the newest kernel has no
working driver yet, the previous kernel stays the default.

There is **no separate prompt** at first login. Earlier builds asked "An NVIDIA card was found, install the driver?" and
then ran only the graphics step, which looked like a full update but was not, so people had to run the app twice. The one
button now does everything, the driver included, in a single run. The cost: a new NVIDIA install uses the open-source
driver until the button is pressed once (the daily reminder only nudges after 14 days).

Secure Boot cannot be fully silent. The window shows a one-time password; after the restart
a blue screen asks the user to "Enroll MOK" and type it. If the blue screen is skipped, or the key was never staged,
Secure Boot rejects the driver and the screen stays black, because the NVIDIA setup also turns the open-source driver
off.

Whether the key is already enrolled is decided by comparing the certificate's SHA-1 fingerprint with the list that
`mokutil --list-enrolled` prints, never by the exit status of `mokutil --test-key`: that status means opposite things in
different mokutil versions. On Fedora 45 it said "success" for a key that was not enrolled, so enrollment was skipped,
and the first real Secure Boot install ended with a signed driver that was never trusted (found 2026-12-11; fixed in
`normie-tools` 0.1-3, `D-22`).

Packages installed (current branch): `akmod-nvidia xorg-x11-drv-nvidia
xorg-x11-drv-nvidia-libs.i686 xorg-x11-drv-nvidia-cuda libva-nvidia-driver(.i686)`. The
legacy branch uses the `-580xx` variants.

## Trying it

**In your VM (safe):** boot the Normie-Live ISO, open "Update & Repair". In the live session
it runs in demo mode (`--dry-run`): you see the whole flow and nothing changes.

**On a real machine with an NVIDIA card, read-only** (changes nothing; run from the repo root):

```
python3 packaging/normie-tools/files/usr/libexec/normie/normie-gpu detect
python3 packaging/normie-tools/files/usr/libexec/normie/normie-gpu plan
sudo python3 packaging/normie-tools/files/usr/libexec/normie/normie-gpu apply --dry-run     # prints the commands only
```

**The automated tests** (simulated GPUs and fake system commands; touch nothing real):

```
python3 -m unittest discover -s tests -v
```

## Not yet verified (be honest with yourself before relying on it)

- Run on one real NVIDIA PC with Secure Boot off (works). A real Secure Boot enrollment has not yet been completed
  end to end (the first attempt found the `--test-key` bug above); the real `pkexec` prompt has not been exercised.
- The window (`normie-update-gui`) has not been run at all: there was no Qt in the environment it was written in.
- `dnf install --skip-unavailable`, `grubby --set-default` and the `mokutil --generate-hash` /
  `--hash-file` flow are used as documented but unconfirmed on Fedora 45.
- Driver package names and branches come from published Fedora 45 guides and RPM Fusion's howto.

## Not built yet

Btrfs snapshot before updating and automatic rollback; offline (reboot-time) updates; firmware
updates; fixing the Visual C++ problem from `APP-DEPENDENCIES.md`; Fedora 45 to 46 upgrades;
NVIDIA Optimus laptops (a second, integrated GPU); NVIDIA setup without an internet connection;
real-hardware testing of an update to `normie-tools` itself.
