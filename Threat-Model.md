# Threat Model

TitaniumOS adapts the threat model of **GrapheneOS** to x86_64 (`amd64-generic`) desktops and laptops running ChromiumOS.

## Adversary Classes Addressed

| Threat Vector | Primary Controls in TitaniumOS |
| :--- | :--- |
| **Untrusted Web / Browser Exploits** | V8 JIT disabled by default (`DefaultJavaScriptJitSetting: 2`), strict `SitePerProcess`, WebGL/WebGPU/WebUSB/Bluetooth/Serial blocked by default, PartitionAlloc MiraclePtr, Clang CFI. |
| **Kernel Privilege Escalation** | Linux 6.6 `CONFIG_CFI_CLANG=y` (non-permissive), `LOCK_DOWN_KERNEL_FORCE_CONFIDENTIALITY`, `INIT_ON_ALLOC`/`FREE`, `SLAB_FREELIST_HARDENED`, `KFENCE`, disabled `io_uring`/`userfaultfd`/`kexec`/`/dev/mem`. |
| **Offline Evil-Maid / Disk Tampering** | Owner-enrolled UEFI Secure Boot (`PK`/`KEK`/`db`), `vboot`, mandatory `--enable_rootfs_verification` (`dm-verity` + FEC + signed roothash), TPM2 PCR-bound `cryptohome`. |
| **DMA Peripheral Attacks** | `CONFIG_INTEL_IOMMU_DEFAULT_ON=y`, `CONFIG_AMD_IOMMU=y`, `iommu=force`, `efi=disable_early_pci_dma`, FireWire kernel drivers blacklisted. |
| **Compromised Update Server / MitM** | HTTPS-only TLS 1.3 (`X25519MLKEM768`) pinned [Offutt](https://github.com/adpaolucci/Offutt/wiki) endpoint (`offutt.ca`), offline hybrid **Ed25519 + ML-DSA-87** catalog with `expires_at` anti-freeze check, streaming **SHA-512** + RSA-4096 payload signatures verified against read-only `vroot` keys, `min_allowed_version` rollback floor. |
| **Hostile Networks & Compromised VMs** | Default-drop `nftables` inbound policy, per-connection & scan-time Wi-Fi MAC randomization (`shill` + `randomize-mac.sh`), guest `crosvm`/`vmtap*` blocked from RFC1918/CGNAT/link-local LANs. |
| **Cloud Identity & Telemetry Tracking** | Offline TPM2 local accounts (`0001-oobe-local-offline-accounts.patch`), masked `crash-reporter`/`rlz`/`feedback`, stripped `machine-id` in Omaha requests. |
| **Harvest Now, Decrypt Later & Quantum Attack** | Browser `PostQuantumKeyAgreementEnabled` (`X25519MLKEM768`) + `EncryptedClientHello`, Offutt hybrid **Ed25519 + FIPS 204 ML-DSA-87** + **SHA-512**, kernel 256-bit/`SHA-512`/`SHA-3` hygiene (see [Post-Quantum Cryptography](Post-Quantum-Cryptography)). |

## Explicit Hardware & Firmware Boundaries (`amd64-generic`)

Unlike Pixel hardware supported by GrapheneOS (which guarantees Titan M2, verified hardware keystore, and uniform AVB 2.0 fuses), `amd64-generic` spans heterogeneous x86_64 motherboards. TitaniumOS is transparent about these boundaries:

1. **UEFI Secure Boot Strength**: Verified Boot integrity before kernel launch relies on the user clearing factory/Microsoft keys in UEFI Setup Mode, enrolling owner `PK`/`KEK`/`db` keys from `scripts/generate-keys.sh`, and locking UEFI firmware settings with a supervisor password. Commodity x86_64 UEFI Secure Boot and ChromiumOS `vboot` currently rely on RSA signatures until motherboard firmware standardizes PQC boot verification.
2. **IOMMU Enforcement**: Hardware DMA protection requires enabling Intel VT-d or AMD-Vi in BIOS/UEFI firmware so `iommu=force` can isolate PCIe devices.
3. **Below-OS Proprietary Firmware**: Compromise of closed-source platform microcode/management firmware (Intel ME, AMD PSP, UEFI SPI flash prior to firmware write-protection, or embedded controllers) falls outside the OS kernel's verification boundary. The planned **[Titanium RoT](Titanium-RoT)** external hardware companion aims to address pre-boot SPI BIOS flash integrity and out-of-band posture verification on commodity and legacy x86 boards.
4. **No Disabling `dm-verity`**: `scripts/build-image.sh` explicitly rejects `--noenable_rootfs_verification` to prevent silent production of unverified root images.
