# Architecture

## Goals

* Open source end to end, with no telemetry and reproducible, auditable builds
* One branding and configuration source shared by desktop and mobile targets
* Clear separation between distro-agnostic assets and distro-specific build recipes

## High-level components

| Component | Purpose | Location |
|---|---|---|
| Desktop profile (Archiso) | Arch-based live ISO, KDE Plasma, installer launch | desktop/archiso/ |
| Installer (Calamares) | Custom config with dual-boot detection and partition sizing | desktop/archiso/airootfs/etc/calamares/ |
| Theme | Cherry color scheme, look-and-feel, wallpaper, logo | desktop/theme/ |
| Mobile recipes | postmarketOS device and image config | mobile/ |
| Theme packs | Emoji and icon packs | themes/ |
| Specs and docs | Design documents | docs/ |

## Open source transparency and auditability

* All sources are in this repository.
* No telemetry, analytics, or crash reporting in the default install.
* Every release publishes SHA256 checksums, a release manifest with package versions, and build logs.
* Package sources are limited to official Arch repositories, listed in the repo for review.

## Desktop target

* Base: Arch Linux via archiso for the live environment and installed system.
* Desktop environment: KDE Plasma with SDDM.
* Live environment: archiso profile with an airootfs overlay, Plasma, Calamares, and compatibility packages. Supports UEFI and BIOS.

### Installer (Calamares) design

* Dual-boot detection: probes disks for existing Windows (Microsoft EFI entries, NTFS partitions) and other Linux installs before any change.
* Partition size chooser: computes sizes from unallocated space or a shrinkable partition, and only offers shrinking when the filesystem check passes.
* Existing partitions are never modified without explicit confirmation.

### Compatibility layers design

* Windows (.exe): Wine, Proton, and Bottles as optional packages.
* macOS (.dmg and Mach-O): Darling, experimental.

## Mobile target

* Base: postmarketOS, built with pmbootstrap.

## Theme

* Cherry palette and Plasma color scheme in desktop/theme/.
* Theme packs follow docs/theme-pack-spec.md.

## Build pipeline (planned)

1. Validate theme packs, branding assets, and installer configuration
2. Build desktop ISO with mkarchiso (via desktop/archiso/build-iso.sh or the GitHub Actions workflow)
3. Build mobile images (pmbootstrap)
4. Generate checksums and release manifest
5. Publish artifacts

## Open questions

* Which postmarketOS reference device to target first
* Darling coverage: which macOS app classes to document as supported
* Hosting for ISO and image artifacts
