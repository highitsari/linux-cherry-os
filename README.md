# linux-cherry-os

An open source Linux distribution project with two targets:

* Desktop ISO built on Archiso (Arch Linux) with KDE Plasma
* Mobile builds based on postmarketOS

The project also ships a custom emoji and icon theme pack format (see docs/theme-pack-spec.md) and the Cherry theme (desktop/theme/).

## Core features

### 1. Open source transparency and auditability

* All source for the distribution, installer configuration, branding, and build scripts lives in this repository under an open source license.
* No telemetry: the default install ships with no usage reporting, crash uploads, or phone-home services. Any optional network service must be opt-in and documented.
* Every release publishes SHA256 checksums and a release manifest listing exact package versions, so anyone can rebuild the ISO and compare results.
* Package sources are limited to official upstream repositories, and the list of enabled repositories is kept in the repo for review.

### 2. Compatibility layers for Windows and macOS software

* Windows applications (.exe): Wine, Proton, and Bottles integration. Bottles manages isolated Wine prefixes per application.
* macOS applications (.dmg and Mach-O binaries): Darling integration as an experimental layer. A .dmg must be extracted before its app bundle can run, and compatibility varies by application.
* Compatibility layers are optional packages so the base system stays small.

### 3. Dual-boot installer (Calamares)

* Calamares with a custom configuration for linux-cherry.
* Dual-boot detection of existing Windows and Linux installs, shown before any change is made.
* Partition size chooser that offers shrinking only when the filesystem check passes.
* Existing partitions are never modified without explicit confirmation.

### 4. Arch-based archiso live environment

* The desktop live ISO is built with archiso from the profile in desktop/archiso/.
* The live session runs KDE Plasma with SDDM and includes the installer.
* Supports UEFI and BIOS boot.

## Roadmap

### Phase 0: Foundations (current)
* Repository structure, documentation, and specs
* Define the theme pack manifest format

### Phase 1: Desktop ISO
* Archiso profile with KDE Plasma and SDDM
* Calamares installer configuration with dual-boot detection and partition size chooser
* Compatibility layer packages (optional installs)
* Branding overlay: wallpapers, boot splash, Plasma themes
* Automated ISO builds in CI with checksums
* Test matrix: QEMU boot (UEFI and BIOS), live session, install to disk, dual-boot alongside Windows

### Phase 2: Theme packs
* Icon and emoji packs installable from the themes/ tree
* Validator tool for manifests and asset dimensions

### Phase 3: Mobile via postmarketOS
* Device support tracking (start with one reference device)
* pmbootstrap-based build recipes in mobile/

### Phase 4: Release engineering
* Versioning scheme and changelog process
* Signed artifacts and reproducible build goals

## Repository layout

See docs/architecture.md and directory-structure.md.

## Status

Early stage. The ISO build is still being debugged, so no working ISO has been published yet.
