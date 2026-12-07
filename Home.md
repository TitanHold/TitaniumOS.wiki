# TitaniumOS Wiki

**TitaniumOS** (`amd64-titanium`) is a security-hardened, de-Googled fork of the **ChromiumOS** project targeting `amd64-generic` x86_64 hardware. Its goal is to serve as the ChromiumOS equivalent of **GrapheneOS** for Android: eliminating ambient Google telemetry and identity dependencies while systematically raising the bar against browser, kernel, physical, and network exploitation.

## Canonical System Identifiers

| Identifier | Canonical Value |
| :--- | :--- |
| **Portage Board Overlay** | `amd64-titanium` (inherits `amd64-generic`) |
| **Omaha App ID** | `{717A4105-A3D6-46E2-9E41-717A41050001}` |
| **Offutt Update Endpoint** | `https://offutt.ca/service/update2` |
| **Release Channels** | `stable` (`stable-channel`), `beta` (`beta-channel`), `alpha` (`alpha-channel`), `canary` (`canary-channel`) |
| **Version Format** | `YYYY.MM.DD.RR` (e.g., `2026.12.05.0`) |
| **Device Payload Public Key** | `/usr/share/update_engine/update-payload-key.pub.pem` (RSA-4096 SPKI) |
| **Device Catalog Public Keys** | `/usr/share/update_engine/offutt-ed25519.pub` (Ed25519 SPKI) & `/usr/share/update_engine/offutt-mldsa87.pub` (FIPS 204 ML-DSA-87) |
| **License** | MIT License (`Copyright (c) 2026 Andrew D. Paolucci`) |

## Ecosystem Architecture

```mermaid
flowchart LR
    T["TitaniumOS Repo (overlay-amd64-titanium)"] -->|"Builds verified OS image + CrAU payloads"| B["build-image.sh (dm-verity enforced)"]
    B -->|"Signed offline via Ed25519 + ML-DSA-87 + RSA-4096"| O["Offutt (offutt-ctl & offutt-server)"]
    O -->|"TLS 1.3 (X25519MLKEM768) Omaha v3 OTA"| D["amd64-titanium Devices"]
    W["TitaniumOS.org"] -->|"Zero-third-party docs & verification guides"| D
    R["Titanium RoT (Planned)"] -.->|"External SPI BIOS gating + OOB attestation"| D
```

## Wiki Index

### Architecture & Security Model
1. **[Architecture Overview](Architecture-Overview)** — Verified Boot chain, Portage overlay graph, and dual-allocator design (`hardened_malloc` + PartitionAlloc MiraclePtr).
2. **[Threat Model](Threat-Model)** — Protected assets, adversary capabilities, hardware root-of-trust boundaries on `amd64-generic`, and non-goals.
3. **[GrapheneOS Parity Matrix](GrapheneOS-Parity-Matrix)** — Side-by-side mapping of GrapheneOS protections to concrete TitaniumOS overlays, configs, and patches.

### The Four Hardening Pillars & PQC
4. **[De-Googling & Offline Accounts](De-Googling-and-Offline-Accounts)** — Stripping Gaia OAuth, `metrics_daemon`, `rlz`, and `crash-reporter`, plus Offutt pinning.
5. **[Kernel & Memory Hardening](Kernel-and-Memory-Hardening)** — Linux 6.6 KSPP/Clang CFI Kconfig, 256-bit/`SHA-512` crypto hygiene, runtime sysctls, modprobe blacklists, and GrapheneOS `hardened_malloc`.
6. **[Hardened Chromium Browser](Hardened-Chromium-Browser)** — Vanadium-equivalent GN compile flags, managed enterprise policies (`PostQuantumKeyAgreementEnabled`), JIT-disabled defaults, and renderer flags.
7. **[Network & VM Isolation](Network-and-VM-Isolation)** — Default-drop `nftables` policy, guest VM RFC1918/link-local egress isolation, `shill` Wi-Fi MAC randomization, and hardened `crosvm`.
8. **[Post-Quantum Cryptography](Post-Quantum-Cryptography)** — Hybrid **Ed25519 + ML-DSA-87** + **SHA-512** OTA signing, TLS 1.3 `X25519MLKEM768` + ECH, kernel crypto hygiene, and UEFI/vboot hardware boundaries.
9. **[Dropped ChromiumOS Features](Dropped-ChromiumOS-Features)** — Complete Tier 1 & Tier 2 exclusion catalog (`missive`, `featured`, PDFium V8/XFA, 32-bit compat, USBGuard, NTS `chrony`, `profiles/appliance`) and preserved sandboxing invariants.

### Operations, Building, & Verification
10. **[Verified Boot & Key Management](Verified-Boot-and-Key-Management)** — Offline key generation (`PK`, `KEK`, `db`, `vboot`, Offutt RSA-4096 + Ed25519 + ML-DSA-87) and UEFI enrollment.
11. **[Building from Source](Building-from-Source)** — Syncing upstream ChromiumOS with `manifests/local_manifest.xml`, applying `SERIES` patches, and running `build-image.sh`.
12. **[Installation & Verification](Installation-and-Verification)** — Pre-flash cryptographic verification (`offutt-ctl verify-payload --mldsa87-sig ... --expected-sha512 ...`), USB installation, and post-boot host audits.
13. **[Contributing & CI](Contributing-and-CI)** — Running `scripts/verify-repo.py`, patch hygiene, and GitHub Actions SHA-256 repository workflows.
14. **[Updates, Patching, & CVE Monitoring](Updates-Patching-and-CVE-Monitoring)** — GrapheneOS vs. ChromiumOS release mechanics, linear `SERIES` rebasing, staged Offutt channel gates, and automated upstream CVE feeds.

### Future Hardware: Titanium RoT
15. **[Titanium RoT Overview](Titanium-RoT)** — Planned external `STM32H723` + SPI TPM 2.0 + USB HSM Platform Root of Trust (`adpaolucci/titanium-rot`), competitive positioning, and 3-phase roadmap.
16. **[Titanium RoT Hardware Design](Titanium-RoT-Hardware-Design)** — Prototype BoM, conflict-free `STM32H723ZGT6` pinout, `TS3A27518E` SPI mux, `SN74AVC4T774` isolator, `BSS138` reset gate, and dual 12/14-1 pin TPM headers.
17. **[Titanium RoT Boot Protocol](Titanium-RoT-Boot-Protocol)** — `S0`–`S7` cold-boot state machine, safe Hi-Z SPI bus handover, TPM 2.0 PCR extension & dual-signing, and Composite USB Gadget protocol.
