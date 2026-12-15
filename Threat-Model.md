# Threat Model

TitaniumOS adapts the threat model of **GrapheneOS** to x86_64 (`amd64-generic`) desktops, laptops, and VMs running ChromiumOS.

## Adversary Classes Addressed

| Threat Vector | Primary Controls in TitaniumOS |
| :--- | :--- |
| **Untrusted Web / Browser Exploits** | V8 JIT disabled by default (`DefaultJavaScriptJitSetting: 2`), strict `SitePerProcess` (`0004` + `0008`), WebGL/WebGPU/WebUSB/Bluetooth/Serial blocked by default, PDFium V8/XFA & NaCl stripped, fail-closed `libcups.so.2` stub (`titaniumos-cups-stub`), PartitionAlloc MiraclePtr, Clang CFI. |
| **Kernel & Daemon Privilege Escalation** | Linux 6.6 `CONFIG_CFI_CLANG=y` (non-permissive), `LOCK_DOWN_KERNEL_FORCE_CONFIDENTIALITY`, `INIT_ON_ALLOC`/`FREE`, `SLAB_FREELIST_HARDENED`, `KFENCE`, SHA-512 forced module signatures (`CONFIG_MODULE_SIG_FORCE=y`), disabled `io_uring`/`userfaultfd`/`kexec`/`/dev/mem`, `ptrace_scope = 2`, `hardened_malloc` (`CONFIG_SEAL_METADATA=false`) across 10 system daemons, `featured` daemon stripped to `libfeatures.so`. |
| **Offline Evil-Maid / Disk Tampering** | Owner-enrolled UEFI Secure Boot (`PK`/`KEK`/`db` RSA-4096 `.auth`), `vboot` (**RSA-8192 + SHA-512**), mandatory `--enable-rootfs-verification` (`dm_verity.error_behavior=eio` + FEC + signed roothash), pure TPM 2.0 (`-tpm tpm2 -tpm_dynamic` + `0011` + `0012`) PCR-bound `cryptohome`. |
| **DMA & USB Peripheral Attacks** | `CONFIG_INTEL_IOMMU_DEFAULT_ON=y`, `CONFIG_AMD_IOMMU=y`, `iommu=force`, `efi=disable_early_pci_dma`, FireWire/Thunderbolt/USB4 blocked, persistent USBGuard allowlisting (`/etc/usbguard/rules.conf`). |
| **Compromised Update Server / MitM** | HTTPS-only TLS 1.3 (`X25519MLKEM768`) pinned [Offutt](https://github.com/TitanHold/Offutt/wiki) endpoint (`offutt.ca`, `/etc/titaniumos/update_engine.conf`), offline hybrid **Ed25519 + ML-DSA-87** catalog with `expires_at` anti-freeze check, streaming **SHA-512** + RSA-4096 payload signatures, OpenSSH **ECDSA P-521** `.sig` + `.offutt.sig.json`, and `min_allowed_version` rollback floor. |
| **Hostile Networks & Compromised VMs** | Default-drop `nftables` inbound policy, per-connection & scan-time Wi-Fi MAC randomization (`shill` + `randomize-mac.sh`), `0010`-enforced `crosvm` hardening (`enable_gpu_virgl=false`, `--no-smt`, `--no-usb`, no shared dirs), guest `crosvm`/`vmtap*` blocked from RFC1918/CGNAT/link-local LANs, optional `profiles/appliance` without KVM. |
| **Cloud Identity & Telemetry Tracking** | Offline TPM2 local accounts (`0001-oobe-local-offline-accounts.patch`), masked `crash-reporter`/`rlz`/`feedback`/`missive`/`tlsdate`, `metrics_daemon` uploaders no-oped (`0003`), captive probes stripped (`0005`), NTS-authenticated `chrony`, `CHROMEOS_RELEASE_NAME=Chromium OS` preserved only for `IsRunningOnChromeOS()`. |
| **Harvest Now, Decrypt Later & Quantum Attack** | Browser `PostQuantumKeyAgreementEnabled` (`X25519MLKEM768`) + `EncryptedClientHello`, Offutt hybrid **Ed25519 + FIPS 204 ML-DSA-87** + **SHA-512**, `RSA-8192` `vboot`, `ECDSA P-521` release signatures, kernel 256-bit/`SHA-512`/`SHA-3` hygiene (see [Post-Quantum Cryptography](Post-Quantum-Cryptography)). |

## Explicit Hardware & Firmware Boundaries (`amd64-generic`)

Unlike Pixel hardware supported by GrapheneOS (which guarantees Titan M2, verified hardware keystore, and uniform AVB 2.0 fuses), `amd64-generic` spans heterogeneous x86_64 motherboards. TitaniumOS is transparent about these boundaries:

1. **UEFI Secure Boot Strength**: Verified Boot integrity before kernel launch relies on the user clearing factory/Microsoft keys in UEFI Setup Mode, enrolling owner `PK`/`KEK`/`db` keys from `scripts/generate-keys.sh` (`.der`/`.esl`/`.auth`), and locking UEFI firmware settings with a supervisor password. Commodity x86_64 UEFI Secure Boot and ChromiumOS `vboot` rely on RSA signatures until motherboard firmware standardizes PQC boot verification.
2. **IOMMU & Microcode Enforcement**: Hardware DMA protection requires enabling Intel VT-d or AMD-Vi in BIOS/UEFI firmware so `iommu=force` can isolate PCIe devices; TitaniumOS embeds Intel and AMD CPU microcode directly into `vmlinuz` (`CONFIG_EXTRA_FIRMWARE`) so early CPU mitigations load before userspace starts.
3. **Below-OS Proprietary Firmware**: Compromise of closed-source platform microcode/management firmware (Intel ME, AMD PSP, UEFI SPI flash prior to firmware write-protection, or embedded controllers) falls outside the OS kernel's verification boundary. The planned **[Titanium RoT](Titanium-RoT)** external hardware companion aims to address pre-boot SPI BIOS flash integrity and out-of-band posture verification on commodity and legacy x86 boards.
4. **No Disabling `dm-verity`**: `scripts/build-image.sh` explicitly rejects `--noenable_rootfs_verification` to prevent silent production of unverified root images.
5. **Production vs. Testing Profiles**: Only `profiles/base` and `profiles/appliance` enforce pure TPM 2.0 (`-tpm tpm2 -tpm_dynamic` + `0011` + `0012`) and screen locking; `profiles/dev-autologin` enables `titaniumos_autologin` + `tpm_insecure_fallback` exclusively for headless KVM/Hyper-V CI.
