# TitaniumOS Wiki

> [!WARNING]
> **Status: Alpha — Experimental No-Login Test/Development Build Published (`dev-autologin`), Not Ready for Production Use.** Initial v1 Alpha test images ([`2026.12.15.4-alpha.1`](https://github.com/TitanHold/TitaniumOS/releases/tag/2026.12.15.4-alpha.1)) ship raw GPT/USB (`.img.zst`), QEMU/KVM (`.qcow2.zst`), and Hyper-V (`.vhdx.zst`) bundles signed with experimental Alpha dev keys. Live `offutt.ca` OTA endpoints remain closed until Beta (planned Q1 2027).

**TitaniumOS** (`amd64-titanium`) is a security-hardened, de-Googled fork of the **ChromiumOS** project targeting `amd64-generic` x86_64 hardware. Its goal is to serve as the ChromiumOS equivalent of **GrapheneOS** for Android: eliminating ambient Google telemetry and identity dependencies while systematically raising the bar against browser, kernel, physical, and network exploitation.

## Experimental v1 Alpha Pre-Release & Screenshots (`2026.12.15.4-alpha.1`)

- **Pre-Release**: [`TitaniumOS v1 Alpha (2026.12.15.4-alpha.1)`](https://github.com/TitanHold/TitaniumOS/releases/tag/2026.12.15.4-alpha.1) *(experimental `dev-autologin` no-login test/dev build; VM & real-hardware USB evaluation only)*.

| Desktop & Offline Start Page | App Launcher (`dev-autologin`) |
| :---: | :---: |
| ![TitaniumOS 2026.12.15.4 start page](https://raw.githubusercontent.com/TitanHold/TitaniumOS/main/docs/screenshots/desktop-start.png) | ![TitaniumOS 2026.12.15.4 launcher](https://raw.githubusercontent.com/TitanHold/TitaniumOS/main/docs/screenshots/desktop-launcher.png) |

## Canonical System Identifiers

| Identifier | Canonical Value |
| :--- | :--- |
| **Portage Board Overlay** | `amd64-titanium` (inherits `amd64-generic`; profiles: `base`, `appliance`, `dev-autologin`) |
| **Omaha App ID** | `{717A4105-A3D6-46E2-9E41-717A41050001}` |
| **Offutt Update Endpoint** | `https://offutt.ca/service/update2` (`/etc/titaniumos/update_engine.conf`) |
| **Release Channels** | `stable` (`stable-channel`), `beta` (`beta-channel`), `alpha` (`alpha-channel`), `canary` (`canary-channel`) |
| **Version Format** | `YYYY.MM.DD.RR` (e.g., `2026.12.08.1`) |
| **OS Identity (`os-release` / `lsb-release`)** | `/etc/os-release`: `NAME=TitaniumOS`, `ID=chromiumos` · `/etc/lsb-release`: `CHROMEOS_RELEASE_NAME=Chromium OS` (required by `IsRunningOnChromeOS()`), `CHROMEOS_RELEASE_DESCRIPTION=TitaniumOS ...` |
| **UEFI & `vboot` Signing Keys** | UEFI `PK`/`KEK`/`db` (RSA-4096, `.der`/`.esl`/`.auth`); `vboot` `root_key` & `recovery_key` (RSA-8192 + SHA-512), `kernel_data_key` (RSA-4096 + SHA-512) |
| **Release Image Signing Key** | OpenSSH **ECDSA P-521** (`ecdsa-sha2-nistp521`, `.sig` verified via `ssh-keygen -Y verify`) + detached `.offutt.sig.json` |
| **Device Payload Public Key** | `/usr/share/update_engine/update-payload-key.pub.pem` (RSA-4096 SPKI) |
| **Device Catalog Public Keys** | `/usr/share/update_engine/offutt-ed25519.pub` (Ed25519 SPKI) & `/usr/share/update_engine/offutt-mldsa87.pub` (FIPS 204 ML-DSA-87) |
| **License** | MIT License (`Copyright (c) 2026 Andrew D. Paolucci`) |

## Ecosystem Architecture

```mermaid
flowchart LR
    T["TitaniumOS Repo (overlay-amd64-titanium)"] -->|"Builds verified OS image + CrAU payloads"| B["build-image.sh (dm-verity eio enforced)"]
    B -->|"Signed offline via Ed25519 + ML-DSA-87 + ECDSA P-521 + RSA-4096/8192"| O["Offutt (offutt-ctl & offutt-server)"]
    O -->|"TLS 1.3 (X25519MLKEM768) Omaha v3 OTA"| D["amd64-titanium Devices"]
    W["TitaniumOS.org"] -->|"Zero-third-party docs & verification guides"| D
    R["Titanium RoT (Planned)"] -.->|"External SPI BIOS gating + OOB attestation"| D
```

## Wiki Index

### Architecture & Security Model
1. **[Architecture Overview](Architecture-Overview)** — Verified Boot chain, Portage overlay graph, `base`/`appliance`/`dev-autologin` profiles, `WS-2.5` bare-metal hardware parity, and dual-allocator design (`hardened_malloc` + PartitionAlloc MiraclePtr).
2. **[Threat Model](Threat-Model)** — Protected assets, adversary capabilities, hardware root-of-trust boundaries on `amd64-generic`, and non-goals.
3. **[GrapheneOS Parity Matrix](GrapheneOS-Parity-Matrix)** — Side-by-side mapping of GrapheneOS protections to concrete TitaniumOS overlays, configs, and 12-patch `SERIES`.
4. **[Enterprise Identity & Management (Planned)](Enterprise-Identity-and-Management)** — Local TPM 2.0 user provisioning (`profiles/base`), opt-in Cloudflare Access / Synology DSM 7.2+ / Windows Server AD DS identity (`OIDC`, pure-Rust `LDAPS 636`, `AD CS`, `NPS`), `RFC 5424` TLS `6514` & Windows Event Log telemetry, local Offutt mirror (`Web Station` / `IIS + DFSR`), and offline PQC-signed policies & bounded actions.

### The Four Hardening Pillars & PQC
4. **[De-Googling & Offline Accounts](De-Googling-and-Offline-Accounts)** — Stripping Gaia OAuth (`0001`), `metrics_daemon`/`crash-reporter` (`0003`), `featured` daemon (`libfeatures.so`), `cups` (`libcups.so.2` stub), branding/DuckDuckGo start page (`titaniumos-branding`), and Offutt pinning (`/etc/titaniumos/update_engine.conf`).
5. **[Kernel & Memory Hardening](Kernel-and-Memory-Hardening)** — Linux 6.6 KSPP/Clang CFI & `WS-2.5` hardware Kconfig, 256-bit/`SHA-512` crypto hygiene, runtime sysctls (`ptrace_scope = 2`), modprobe blacklists, and GrapheneOS `hardened_malloc` (`CONFIG_SEAL_METADATA=false`, 10 daemons).
6. **[Hardened Chromium Browser](Hardened-Chromium-Browser)** — Vanadium-equivalent GN compile flags, non-overlapping managed policies (`titaniumos-hardening.json` + `titaniumos-branding.json`), `0004` + `0008` runtime flags, and DataPack v5 rebranding.
7. **[Network & VM Isolation](Network-and-VM-Isolation)** — Default-drop `nftables` policy, guest VM RFC1918/link-local egress isolation, `shill` Wi-Fi MAC randomization, and `0010`-enforced `crosvm` hardening.
8. **[Post-Quantum Cryptography](Post-Quantum-Cryptography)** — Hybrid **Ed25519 + ML-DSA-87** + **SHA-512** OTA signing, ECDSA P-521 release signing, RSA-8192 `vboot`, TLS 1.3 `X25519MLKEM768` + ECH, kernel crypto hygiene, and UEFI hardware boundaries.
9. **[Dropped ChromiumOS Features](Dropped-ChromiumOS-Features)** — Complete Tier 1 & Tier 2 exclusion catalog (`missive`, `featured` daemon strip, `titaniumos-cups-stub`, PDFium V8/XFA, 32-bit compat, USBGuard, NTS `chrony`, `profiles/appliance`) and preserved sandboxing invariants.

### Operations, Building, & Verification
10. **[Verified Boot & Key Management](Verified-Boot-and-Key-Management)** — Offline key generation (`PK`, `KEK`, `db` `.der`/`.esl`/`.auth`, RSA-8192 `vboot`, ECDSA P-521, Offutt RSA-4096 + Ed25519 + ML-DSA-87), `encrypt-keys.sh`, and UEFI enrollment.
11. **[Building from Source](Building-from-Source)** — Syncing upstream ChromiumOS (`local_manifest.xml` SHA-256 `git-repo` caveat), applying `0001`–`0012` `SERIES` patches, and running `build-image.sh` (`--profile`, `--hyperv`).
12. **[Installation & Verification](Installation-and-Verification)** — Pre-flash cryptographic verification (`ssh-keygen -Y verify`, `offutt-ctl verify-payload`, `SHA512SUMS.txt`), USB & Hyper-V Gen 2 VHDX installation, `verify-kvm.py`, and post-boot host audits.
13. **[Contributing & CI](Contributing-and-CI)** — Running `scripts/verify-repo.py`, `scripts/run-tests.sh --strict`, patch hygiene, and GitHub Actions SHA-256 repository workflows (`--bits 4096`).
14. **[Updates, Patching, & CVE Monitoring](Updates-Patching-and-CVE-Monitoring)** — GrapheneOS vs. ChromiumOS release mechanics, linear `0001`–`0012` `SERIES` rebasing, tracked public ChromiumOS forks (`upstream-sources.json`), `hardware-baseline.json`, and automated upstream CVE feeds.

### Future Hardware: Titanium RoT
15. **[Titanium RoT Overview](Titanium-RoT)** — Planned external `STM32H723` (`< 5 ms` wake) + SPI TPM 2.0 + USB HSM Platform Root of Trust (`TitanHold/titanium-rot`), competitive positioning, and 3-phase roadmap.
16. **[Titanium RoT Hardware Design](Titanium-RoT-Hardware-Design)** — Prototype BoM, conflict-free `STM32H723ZGT6` pinout, `TS3A27518E` SPI mux, `SN74AVC4T774` isolator, `BSS138` reset gate, and dual 12/14-1 pin TPM headers.
17. **[Titanium RoT Boot Protocol](Titanium-RoT-Boot-Protocol)** — `S0`–`S7` cold-boot state machine, safe Hi-Z SPI bus handover, TPM 2.0 PCR extension & dual-signing, and Composite USB Gadget protocol.
