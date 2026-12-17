# Aetheris

**Aetheris** is an experimental, rootless iOS jailbreak research project based on the open-source [Dopamine](https://github.com/opa334/Dopamine) project.

> **Compatibility warning:** iOS 27.0 is a research target, not a confirmed supported firmware. No successful jailbreak on the target device or firmware is claimed.

## Research target

- **Device:** iPhone 11
- **SoC:** Apple A13 Bionic (arm64e)
- **Firmware target:** iOS 27.0
- **Jailbreak design:** Rootless, following Dopamine's existing architecture

## Project goals

- Understand and document the inherited codebase and its security assumptions.
- Preserve the upstream rootless design unless research demonstrates a reason to change it.
- Make small, reviewable, reproducible changes.
- Add build and validation automation where it can run safely and reliably.
- Verify device and firmware compatibility before advertising support.

## Current status

- [x] Public Aetheris repository created from the Dopamine codebase.
- [x] Initial project identity and research target documented.
- [ ] Audit inherited build system, dependencies, and app identity.
- [x] Add a macOS GitHub Actions source-build workflow (`.github/workflows/aetheris-build.yml`).
- [ ] Run the workflow and establish a successful reproducible baseline build.
- [ ] Investigate iOS 27.0 compatibility on A13.
- [ ] Validate any changes on a test device before claiming functionality.

A successful build does **not** by itself prove that a jailbreak works. Until the target firmware has been tested, Aetheris should be considered experimental and unverified.

## Upstream project and attribution

Aetheris is based on [Dopamine by opa334](https://github.com/opa334/Dopamine). The upstream project and its contributors retain their original authorship. This repository preserves the upstream MIT license and notices; see [LICENSE.md](LICENSE.md).

Aetheris is an independent research fork and is not an official Dopamine release.
