# Architecture Overview

TitaniumOS extends ChromiumOS (`amd64-generic`) through an isolated Portage board overlay (`overlay-amd64-titanium`), a Linux 6.6 LTS kernel hardening fragment, Vanadium-aligned Chromium GN build flags, and a minimal four-patch upstream series.

## Five-Stage Verified Boot & Isolation Chain

```mermaid
flowchart TD
    S1["01. UEFI Secure Boot (Owner PK / KEK / db)"] -->|"Verifies EFI kernel stub"| S2["02. Linux 6.6 Hardened Kernel (Clang CFI + Confidentiality Lockdown)"]
    S2 -->|"Mounts signed roothash + FEC"| S3["03. Immutable dm-verity RootFS (vroot)"]
    S3 -->|"Enforces sysctls, nftables, and browser policy"| S4["04. Local TPM2 Cryptohome (Zero Gaia OAuth)"]
    S4 -->|"Hosts sandboxed user workloads"| S5["05. Hardened Chromium + Locked crosvm VMs"]
```

Any modification to `/etc/chromium/policies/managed/titaniumos-hardening.json`, `/etc/sysctl.d/99-titaniumos-kspp.conf`, `/etc/nftables/titaniumos-firewall.nft`, `/etc/update_engine.conf`, or `/usr/share/update_engine/` breaks `dm-verity` root verification (`dm_verity.error_behavior=eio`) and refuses execution.

> [!NOTE]
> **Future Stage 0 Hardware Companion:** For generic or legacy x86_64 motherboards lacking hardware-enforced firmware gating, the planned **[Titanium RoT](Titanium-RoT)** (`adpaolucci/titanium-rot`) project adds an external `STM32H723` + discrete SPI TPM 2.0 + USB HSM bridge that verifies SPI BIOS flash while holding `RST#` prior to Stage 01 UEFI execution.

## Portage Overlay Hierarchy

`overlay-amd64-titanium/metadata/layout.conf` inherits directly from `portage-stable`, `chromiumos`, `eclass-overlay`, and `amd64-generic`, with `profiles/base/parent` set to `amd64-generic:base`:

```mermaid
flowchart LR
    V["virtual/target-os (target-os-1-r1)"] --> TB["chromeos-base/titaniumos-base"]
    TB --> TH["chromeos-base/titaniumos-hardening"]
    TB --> TBP["chromeos-base/titaniumos-browser-policy"]
    TB --> TOC["chromeos-base/titaniumos-offutt-config"]
    TB --> TNI["chromeos-base/titaniumos-net-vm-isolation"]
    TB --> HM["sys-libs/hardened_malloc (v13)"]
```

- `chromeos-base/titaniumos-hardening`: Installs `/etc/sysctl.d/99-titaniumos-kspp.conf`, `/etc/modprobe.d/titaniumos-blacklist.conf`, `/etc/init/titaniumos-hardening.conf` (Upstart job), `/etc/usbguard/rules.conf`, and `/etc/chrony/chrony.conf` (NTS time sync).
- `chromeos-base/titaniumos-offutt-config`: Installs `/etc/update_engine.conf`, `/usr/share/titaniumos/lsb-release.template`, and provisions `/usr/share/update_engine/{update-payload-key.pub.pem,offutt-ed25519.pub,offutt-mldsa87.pub}` during verified image builds.
- `chromeos-base/titaniumos-browser-policy`: Installs `/etc/chromium/policies/managed/titaniumos-hardening.json` and `/etc/chrome_dev.conf`.
- `chromeos-base/titaniumos-net-vm-isolation`: Installs `/etc/nftables/titaniumos-firewall.nft`, `/etc/init/titaniumos-net-hardening.conf`, `/usr/sbin/randomize-mac.sh`, `/etc/titaniumos/vm-hardening.json`, and `/usr/share/policy/crosvm-seccomp-strict.policy` (omitted when building with `profiles/appliance`).
- `sys-libs/hardened_malloc`: Builds GrapheneOS `hardened_malloc` (`CONFIG_SEAL_METADATA=true`) into `/usr/lib64/libhardened_malloc.so` plus `/usr/bin/with-hardened-malloc`.

See [Dropped ChromiumOS Features](Dropped-ChromiumOS-Features) for the Workstation vs. Browser-Appliance profile breakdown and preserved sandboxing invariants.

## Dual-Allocator Strategy

Chromium's browser and renderer processes already rely on **PartitionAlloc** with **BackupRefPtr (MiraclePtr)** enabled via `gn/chromium-titanium.args`. Placing `libhardened_malloc.so` into `/etc/ld.so.preload` globally would conflict with PartitionAlloc internals.

TitaniumOS therefore uses a split allocator architecture:
- **Chromium**: Compiled with `use_partition_alloc = true`, `use_partition_alloc_as_malloc = true`, and `enable_backup_ref_ptr_support = true` alongside Clang ThinLTO CFI (`is_cfi = true`).
- **System Daemons & Tools**: Selectively load `libhardened_malloc.so` via `/usr/bin/with-hardened-malloc` and `/etc/titaniumos/hardened-malloc-daemons.list` (`update_engine`, `shill`, `cryptohomed`, `chapsd`, `crosvm`, `trunksd`, `attestationd`).
