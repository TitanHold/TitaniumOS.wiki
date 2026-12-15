# Architecture Overview

TitaniumOS extends ChromiumOS (`amd64-generic`) through an isolated Portage board overlay (`overlay-amd64-titanium`), Linux 6.6 LTS kernel hardening and hardware enablement fragments, Vanadium-aligned Chromium GN build flags, and an ordered 12-patch upstream series (`patches/chromiumos/SERIES`).

## Five-Stage Verified Boot & Isolation Chain

```mermaid
flowchart TD
    S1["01. UEFI Secure Boot (Owner PK / KEK / db)"] -->|"Verifies signed bootx64.efi"| S2["02. ChromiumOS vboot (RSA-8192 + SHA-512) & Linux 6.6 Hardened Kernel"]
    S2 -->|"Mounts signed roothash + FEC (eio)"| S3["03. Immutable dm-verity RootFS (vroot)"]
    S3 -->|"Enforces sysctls, nftables, and browser policy"| S4["04. Pure TPM 2.0 Local Cryptohome (Zero Gaia OAuth)"]
    S4 -->|"Hosts sandboxed user workloads"| S5["05. Hardened Chromium + Locked crosvm VMs"]
```

Any modification to `/etc/chromium/policies/managed/titaniumos-hardening.json`, `/etc/chromium/policies/managed/titaniumos-branding.json`, `/etc/sysctl.d/99-titaniumos-kspp.conf`, `/etc/nftables/titaniumos-firewall.nft`, `/etc/titaniumos/update_engine.conf`, or `/usr/share/update_engine/` breaks `dm-verity` root verification (`dm_verity.error_behavior=eio`) and refuses execution.

> [!NOTE]
> **Future Stage 0 Hardware Companion:** For generic or legacy x86_64 motherboards lacking hardware-enforced firmware gating, the planned **[Titanium RoT](Titanium-RoT)** (`TitanHold/titanium-rot`) project adds an external `STM32H723` + discrete SPI TPM 2.0 + USB HSM bridge that verifies SPI BIOS flash while holding `RST#` prior to Stage 01 UEFI execution.

## Portage Overlay Hierarchy & Profiles

`overlay-amd64-titanium/metadata/layout.conf` inherits directly from `portage-stable`, `chromiumos`, `eclass-overlay`, and `amd64-generic`, with `profiles/base/parent` set to `amd64-generic:base`:

```mermaid
flowchart LR
    V["virtual/target-os (target-os-1-r11)"] --> TB["chromeos-base/titaniumos-base"]
    TB --> TH["chromeos-base/titaniumos-hardening"]
    TB --> TBP["chromeos-base/titaniumos-browser-policy"]
    TB --> TBR["chromeos-base/titaniumos-branding"]
    TB --> TOC["chromeos-base/titaniumos-offutt-config"]
    TB --> TNI["chromeos-base/titaniumos-net-vm-isolation"]
    TB --> HM["sys-libs/hardened_malloc (v13)"]
```

- `chromeos-base/titaniumos-hardening`: Installs `/etc/sysctl.d/99-titaniumos-kspp.conf`, `/etc/modprobe.d/titaniumos-blacklist.conf`, `/etc/init/titaniumos-hardening.conf` and `titaniumos-hardening-audit.conf` (Upstart jobs), `/etc/usbguard/rules.conf`, `/etc/chrony/chrony.conf` (NTS time sync), and `/etc/gesture/50-hyperv-mouse.conf` (`Mouse CPI=266`).
- `chromeos-base/titaniumos-offutt-config`: Installs `/etc/titaniumos/update_engine.conf`, `/usr/share/titaniumos/lsb-release.template` (preserving `CHROMEOS_RELEASE_NAME=Chromium OS` for `base::SysInfo::IsRunningOnChromeOS()`), and provisions `/usr/share/update_engine/{update-payload-key.pub.pem,offutt-ed25519.pub,offutt-mldsa87.pub}` during verified image builds.
- `chromeos-base/titaniumos-browser-policy`: Installs `/etc/chromium/policies/managed/titaniumos-hardening.json` and `/etc/chrome_dev.conf`.
- `chromeos-base/titaniumos-branding`: Installs `/etc/os-release.d` fields (`NAME=TitaniumOS`, `ID=chromiumos`), `/etc/chromium/policies/managed/titaniumos-branding.json` (DuckDuckGo default search + offline start page), Frecon splash background (`0xff0d1015`), wallpapers, and `rebrand_rootfs.sh` / `rebrand_chrome_paks.py` invoked from `board_specific_setup.sh` (`board_finalize_base_image()`).
- `chromeos-base/titaniumos-cups-stub`: Compiles a minimal fail-closed `libcups.so.2` ABI stub (`cups-stub.c`) satisfying prebuilt `chromeos-chrome`'s `DT_NEEDED: libcups.so.2` while keeping `net-print/cups` masked and printing disabled.
- `chromeos-base/featured`: Library-only override (`featured-0.0.1-r1000.ebuild`) installing `libfeatures.so` / `libfeatures_c.so` C++ ABI and headers while stripping `/sbin/featured`, D-Bus activation, Upstart jobs, and `platform-features.json` so zero Finch daemon runs on rootfs.
- `chromeos-base/titaniumos-net-vm-isolation`: Installs `/etc/nftables/titaniumos-firewall.nft`, `/etc/init/titaniumos-net-hardening.conf`, `/usr/sbin/randomize-mac.sh`, `/etc/titaniumos/vm-hardening.json`, and `/usr/share/policy/crosvm-seccomp-strict.policy` (always present for host `nftables` + MAC randomization; VM host packages omitted in `profiles/appliance`).
- `sys-libs/hardened_malloc`: Builds GrapheneOS `hardened_malloc` v13 (`CONFIG_SEAL_METADATA=false`, `CONFIG_NATIVE=false`) into `/usr/lib64/libhardened_malloc.so` plus `/usr/bin/with-hardened-malloc`.

### Three Board Profiles (`overlay-amd64-titanium/profiles/`)

1. **`profiles/base` (Production Default):** Enforces pure TPM 2.0 (`-tpm tpm2 -tpm_dynamic` for `vboot_reference` and `libhwsec-foundation` paired with `0011-vboot-tpm2-uefi-nvread-authread.patch` and `0012-libhwsec-tpm2-uefi-current-user-pcr11.patch`, zero `tpm_insecure_fallback`), screen locking (`AllowScreenLock: true`, `ChromeOsLockOnIdleSuspend: true`), and Tier 1/Tier 2 exclusions.
2. **`profiles/appliance` (Browser-Appliance):** Inherits `profiles/base`, sets `-kvm_host -crosvm -vm_host -crosvm_strict_isolation -containers -crosvm-gpu -virtio_gpu`, and masks `crosvm`, `vm_host_tools`, `chunnel`, `seneschal`, and `termina-dlc` while keeping host `nftables` and MAC randomization.
3. **`profiles/dev-autologin` (Headless CI/VM Only):** Inherits `profiles/base` and sets `USE="titaniumos_autologin tpm_insecure_fallback"` exclusively for automated headless KVM/Hyper-V CI verification (`0008-titaniumos-autologin-session.patch`). Never use for production hardware releases.

See [Dropped ChromiumOS Features](Dropped-ChromiumOS-Features) for the full exclusion catalog and preserved sandboxing invariants.

## Bare-Metal Hardware Parity (`WS-2.5`)

To support heterogeneous `amd64-generic` laptops, desktops, and VMs without compromising security exclusions:

- **Microcode & Curated Firmware:** `profiles/base/make.defaults` enables `builtin_fw_x86_amd_ucode builtin_fw_x86_intel_ucode` (embedding Intel/AMD CPU microcode into `vmlinuz` via `CONFIG_EXTRA_FIRMWARE`) alongside a curated redistributable `LINUX_FIRMWARE` subset (microcode, Wi-Fi, NICs, i915/amdgpu, and SOF/SST audio DSP — excluding Bluetooth and UVC/IPU camera blobs).
- **Kernel Hardware Fragment & Module Signing:** `kernel/configs/titaniumos-amd64-hardware.config` enables NVMe/VMD/SATA/UFS/SDHCI storage, wired Ethernet, Wi-Fi (`iwlwifi`, `rtw88`, `rtw89`, `mt76`, `ath10k`/`11k`/`12k`, `brcmfmac`), I2C/Elan/RMI4 touchpads, Intel/AMD HDA & SOF audio, DRM KMS (`i915`, `amdgpu`, `radeon`, `nouveau`, `virtio_gpu`), and TPM 2.0 hardware interfaces. All loadable modules (`=m`) are compiled in-tree and signed with ephemeral SHA-512 PKCS#7 keys under `CONFIG_MODULE_SIG_FORCE=y` (446 modules, 0 unsigned in `scripts/hardware-baseline.json`).
- **Graphics & Audio Stacks:** `media-libs/mesa-reven` (`Mesa 24.0.9`, replacing `mesa-llvmpipe`, patched by `0007-mesa-reven-dmabuf-mmap.patch`) backs `virtual/opengles` and `virtual/vulkan-icd`; `media-libs/alsa-ucm-conf` (`1.2.8-r2`, `USE="upstream-ucm2"`, `BSD-3-Clause`) provides upstream UCM2 audio topologies without colliding with `media-sound/adhd`.

## Dual-Allocator Strategy

Chromium's browser and renderer processes already rely on **PartitionAlloc** with **BackupRefPtr (MiraclePtr)** enabled via `gn/chromium-titanium.args`. Placing `libhardened_malloc.so` into `/etc/ld.so.preload` globally would conflict with PartitionAlloc internals.

TitaniumOS therefore uses a split allocator architecture:
- **Chromium**: Compiled with `use_partition_alloc = true`, `use_partition_alloc_as_malloc = true`, and `enable_backup_ref_ptr_support = true` alongside Clang ThinLTO CFI (`is_cfi = true`).
- **System Daemons & Tools**: `hardened_malloc` v13 is built with `CONFIG_SEAL_METADATA=false` (so x86_64 CPUs lacking Intel/AMD PKU/MPK remain supported while retaining guard slabs, zero-on-free, and slot quarantine) and preloaded via `/etc/init/<job>.override` (`limit as unlimited unlimited` on `shill`, `cros-disks`, `chronyd`) and `/usr/bin/with-hardened-malloc` across the 10 daemons in `/etc/titaniumos/hardened-malloc-daemons.list`:
  `update-engine`, `shill`, `cryptohomed`, `chapsd`, `trunksd`, `attestationd`, `cros-disks`, `chronyd`, `usbguard`, `cras` (Chromium retains PartitionAlloc MiraclePtr; `crosvm` is launched by `vm_concierge`; `cras.override` and `usbguard.override` are merged in `titaniumos-hardening`).
