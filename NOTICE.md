# Notice

## Upstream

Normie Linux builds on the **Fedora KIWI descriptions**
(https://forge.fedoraproject.org/releng/fedora-kiwi-descriptions), licensed
GPL-3.0-or-later (see `COPYING`). `kiwi-build` and the helper scripts under
`scripts/` were written by Neal Gompa and other Fedora contributors. Our
changes to Fedora's files are listed in `docs/UPSTREAM-CHANGES.md`.

## Trademarks

"Fedora" and the Fedora logos are trademarks of Red Hat, Inc. Normie Linux is
not affiliated with or endorsed by the Fedora Project or Red Hat.

Fedora's trademark guidelines do not permit redistributing a modified system
under Fedora's name and branding. Normie Linux therefore replaces the branding
packages inherited from Fedora (`fedora-release*`, `fedora-logos`, Fedora's wallpapers
and Plasma look) with its own (`packaging/`, see `docs/REBRANDING.md`). It still says
that it is *based on* Fedora, uses Fedora's package repositories, and keeps `ID_LIKE=fedora`
so Fedora's software recognises it. **Before publishing any Normie Linux ISO** the result is
checked on a built image (Milestone 6 in `docs/ROADMAP.md`); asking Fedora's legal list to look at it is recommended, not required.
Publishing only this source repository is fine now.

## The Normie Linux logo

The logo in `branding/normie-logo.svg` (a flame) is **Designed by Magnific** ([www.magnific.com](https://www.magnific.com)).
It is used under Magnific's licence terms, which require that credit (attribution) on the free plan, so the credit
is shown in the README, the release notes and here. It is not covered by this project's GPL licence, and Magnific
says that who owns AI-generated images is not settled in every country. It contains no Fedora artwork.
The wallpaper, icons and installer images under `packaging/` are generated from it
(`packaging/make-assets.py`), so the same credit applies to them. `packaging/normie-release/` is derived from
Fedora's `generic-release` package (MIT licence, `packaging/normie-release/LICENSE`).

## Third-party software

Builds that include the NormieFull profile pull packages from RPM Fusion,
including software with licenses that restrict redistribution. Check the
license of each such package before publishing an ISO that contains it.
