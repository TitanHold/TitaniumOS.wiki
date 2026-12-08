# Kernel & Memory Hardening

Pillar 2 aligns the Linux 6.6 LTS (`chromeos-6.6`) kernel, bare-metal `WS-2.5` hardware enablement, toolchain compiler flags, runtime sysctls, and userspace system daemon allocators with Kernel Self Protection Project (KSPP) and GrapheneOS baselines.

## 1. Kernel Compile-Time Hardening (`kernel/configs/titaniumos-amd64-hardening.config`)

Applied on top of `chromiumos-x86_64-generic` splitconfig:

- **Control-Flow Integrity & Toolchain**:
  - `CONFIG_CFI_CLANG=y` with `# CONFIG_CFI_PERMISSIVE is not set`
  - `CONFIG_STACKPROTECTOR_STRONG=y`, `CONFIG_FORTIFY_SOURCE=y`, `CONFIG_HARDENED_USERCOPY=y` (`_FALLBACK` disabled)
  - `CONFIG_STRICT_KERNEL_RWX=y`, `CONFIG_STRICT_MODULE_RWX=y`, `CONFIG_ZERO_CALL_USED_REGS=y`, `CONFIG_INIT_STACK_ALL_ZERO=y`
  - `CONFIG_RANDOMIZE_BASE=y`, `CONFIG_RANDOMIZE_MEMORY=y`, `CONFIG_RANDOMIZE_KSTACK_OFFSET_DEFAULT=y`
- **Heap, Slab, & Page Allocators**:
  - `CONFIG_INIT_ON_ALLOC_DEFAULT_ON=y`, `CONFIG_INIT_ON_FREE_DEFAULT_ON=y`
  - `CONFIG_SLAB_FREELIST_RANDOM=y`, `CONFIG_SLAB_FREELIST_HARDENED=y`
  - `CONFIG_SHUFFLE_PAGE_ALLOCATOR=y`, `CONFIG_KFENCE=y`, `CONFIG_VMAP_STACK=y`, `CONFIG_BUG_ON_DATA_CORRUPTION=y`
- **Lockdown, Verified Boot, & Hardware DMA Isolation**:
  - `CONFIG_SECURITY_LOCKDOWN_LSM=y`, `CONFIG_SECURITY_LOCKDOWN_LSM_EARLY=y`, `CONFIG_LOCK_DOWN_KERNEL_FORCE_CONFIDENTIALITY=y`, `CONFIG_SECURITY_YAMA=y`
  - `CONFIG_MODULE_SIG=y`, `CONFIG_MODULE_SIG_FORCE=y`, `CONFIG_MODULE_SIG_ALL=y`, `CONFIG_MODULE_SIG_SHA512=y`
  - `CONFIG_DM_VERITY=y`, `CONFIG_DM_VERITY_FEC=y`, `CONFIG_DM_VERITY_VERIFY_ROOTHASH_SIG=y`
  - `CONFIG_INTEL_IOMMU_DEFAULT_ON=y`, `CONFIG_AMD_IOMMU=y`, `CONFIG_AMD_IOMMU_V2=y`
  - CPU mitigations: `CONFIG_PAGE_TABLE_ISOLATION=y`, `CONFIG_RETPOLINE=y`, `CONFIG_MITIGATION_RFDS=y`, `CONFIG_X86_KERNEL_IBT=y`, `CONFIG_SCHED_CORE=y`
- **Mandatory Sandbox Invariants (Preserved)**:
  - `CONFIG_USER_NS=y`, `CONFIG_SECCOMP=y`, `CONFIG_SECCOMP_FILTER=y` (required by Chromium, `minijail`, and `crosvm`)
- **Disabled Attack Surface (`is not set`)**:
  - **32-bit Compat & Tracing**: `CONFIG_IA32_EMULATION`, `CONFIG_X86_X32_ABI`, `CONFIG_COMPAT`, `CONFIG_STAGING`, `CONFIG_DEBUG_FS`, `CONFIG_KPROBES`, `CONFIG_FTRACE`, `CONFIG_FUNCTION_TRACER`, `CONFIG_KGDB`, `CONFIG_MAGIC_SYSRQ`, `CONFIG_ACPI_CUSTOM_METHOD`, `CONFIG_EFI_TEST`, `CONFIG_X86_MSR`
  - **Dangerous Interfaces**: `CONFIG_DEVMEM`, `CONFIG_DEVKMEM`, `CONFIG_DEVPORT`, `CONFIG_PROC_KCORE`, `CONFIG_KEXEC`, `CONFIG_KEXEC_FILE`, `CONFIG_HIBERNATION`, `CONFIG_IO_URING`, `CONFIG_USERFAULTFD`, `CONFIG_MODIFY_LDT_SYSCALL`, `CONFIG_LEGACY_VSYSCALL_EMULATE`, `CONFIG_LEGACY_VSYSCALL_XONLY` (`CONFIG_LEGACY_VSYSCALL_NONE=y`), `CONFIG_BINFMT_MISC`, `CONFIG_INET_DIAG`
  - **Complex FS, Legacy Buses, & Tier 2 Stacks**: `CONFIG_NFS_FS`, `CONFIG_CIFS`, `CONFIG_NTFS3_FS`, `CONFIG_BTRFS_FS`, `CONFIG_XFS_FS`, `CONFIG_REISERFS_FS`, `CONFIG_CEPH_FS`, `CONFIG_PARPORT`, `CONFIG_PCMCIA`, `CONFIG_ISDN`, `CONFIG_INFINIBAND`, `CONFIG_NFC`, `CONFIG_HAMRADIO`, `CONFIG_FIREWIRE`, `CONFIG_BLK_DEV_FD`, `CONFIG_BT`, `CONFIG_USB4`, `CONFIG_USB_VIDEO_CLASS`
- **Post-Quantum Symmetric / Hash Hygiene**:
  - **Enabled (`=y`)**: `CONFIG_CRYPTO_SHA512`, `CONFIG_CRYPTO_SHA3`, `CONFIG_CRYPTO_AES`, `CONFIG_CRYPTO_XTS`, `CONFIG_CRYPTO_CHACHA20POLY1305`
  - **Disabled (`is not set`)**: `CONFIG_CRYPTO_MD4`, `CONFIG_CRYPTO_DES`, `CONFIG_CRYPTO_DES3_EDE_X86_64`, `CONFIG_CRYPTO_BLOWFISH`, `CONFIG_CRYPTO_CAST5`, `CONFIG_CRYPTO_CAST6`, `CONFIG_CRYPTO_ARC4`

## 2. Bare-Metal Hardware Parity (`WS-2.5`: `titaniumos-amd64-hardware.config` & Microcode)

Applied immediately after `titaniumos-amd64-hardening.config` (and before optional `titaniumos-hyperv.config` when `--hyperv` is passed to `build-image.sh`):

- **Early CPU Microcode**: `CONFIG_MICROCODE=y` with `# CONFIG_MICROCODE_LATE_LOADING is not set`; `profiles/base/make.defaults` sets `USE="builtin_fw_x86_amd_ucode builtin_fw_x86_intel_ucode"` and `virtual/target-os` pulls `sys-firmware/intel-ucode-firmware` + `sys-kernel/linux-firmware` (`amd_ucode`), embedding Intel (`151` files) and AMD (`5` family blobs) microcode directly into `vmlinuz` via `CONFIG_EXTRA_FIRMWARE` (no initramfs required).
- **Curated Redistributable `LINUX_FIRMWARE`**: Includes CPU microcode, Wi-Fi (`iwlwifi-all`, `brcmfmac-all`, `rt2870`, `rtw88*`, `rtw89*`, `mt792*`, `ath10k_*`, `ath11k_*`), wired NICs (`rtl81*`, `ice`), i915/amdgpu graphics, and Intel SOF/SST audio DSP (`adsp_*`, `fw_sst*`), while excluding Bluetooth (`ibt_*`, `rtl_bt-*`) and UVC/IPU camera blobs per Tier 2 exclusions.
- **Bare-Metal Drivers & In-Tree SHA-512 Module Signing**: Enables NVMe/VMD/SATA/UFS/SDHCI storage, Intel LPSS / AMD PMC, Ethernet (`e1000`, `e1000e`, `igb`, `igc`, `ixgbe`, `ice`, `r8169`, `aquantia`, `alx`, `tg3`, `r8152`), Wi-Fi (`iwlwifi`, `rtw88`, `rtw89`, `mt76`/`mt7921e`/`mt7925e`, `ath10k`/`ath11k`/`ath12k`, `brcmfmac`), I2C/Elan/RMI4/ISH/SFH laptop touchpads and HID, HDA/SOF/SoundWire audio (backed by `media-libs/alsa-ucm-conf` `upstream-ucm2` `BSD-3-Clause`), DRM KMS (`i915`, `amdgpu`, `radeon`, `nouveau`, `virtio_gpu` paired with `media-libs/mesa-reven` + `0007`), and hardware I2C/TIS TPM 2.0. Every loadable module (`=m`) is compiled in-tree and signed with ephemeral SHA-512 PKCS#7 keys (`CONFIG_MODULE_SIG_FORCE=y`; `446` signed modules, `0` unsigned in `scripts/hardware-baseline.json`).

## 3. Kernel Command Line (`kernel/cmdline-hardening.txt`)

```text
slab_nomerge init_on_alloc=1 init_on_free=1 page_alloc.shuffle=1
randomize_kstack_offset=on vsyscall=none lockdown=confidentiality
iommu=force intel_iommu=on efi=disable_early_pci_dma
pti=on mitigations=auto,nosmt spectre_v2=on spec_store_bypass_disable=on
l1tf=full,force mds=full,nosmt gather_data_sampling=force
oops=panic panic=10 dm_verity.error_behavior=eio
```

*(Note: `CONFIG_DEBUG_FS` is compiled out and `CONFIG_AMD_IOMMU=y` is enabled directly in Kconfig. When `build-image.sh --hyperv` is passed, `iommu=force` is omitted for Hyper-V guest compatibility and `console=ttyS0,115200n8` is appended.)*

## 4. Runtime Sysctls, Blacklists, USBGuard, & Boot Enforcement

Installed by `chromeos-base/titaniumos-hardening`:
- **`/etc/sysctl.d/99-titaniumos-kspp.conf`**:
  - `kernel.kptr_restrict = 2`, `kernel.dmesg_restrict = 1`, `kernel.perf_event_paranoid = 3`
  - `kernel.unprivileged_bpf_disabled = 1`, `net.core.bpf_jit_harden = 2`
  - `kernel.yama.ptrace_scope = 2` *(restricts `ptrace` to `CAP_SYS_PTRACE`; `ptrace_scope=3` breaks Upstart PID 1 `PTRACE_TRACEME`)*, `kernel.io_uring_disabled = 2`, `vm.unprivileged_userfaultfd = 0`
  - `vm.mmap_rnd_bits = 32`, `vm.mmap_rnd_compat_bits = 16`, `vm.max_map_count = 1048576` *(accommodates `hardened_malloc` guard pages)*, `fs.suid_dumpable = 0`, `kernel.core_pattern = |/bin/false`, `kernel.kexec_load_disabled = 1`, `kernel.sysrq = 0`
  - `fs.protected_symlinks = 1`, `fs.protected_hardlinks = 1`, `fs.protected_fifos = 2`, `fs.protected_regular = 2`
  - Strict IPv4/IPv6 anti-spoofing (`rp_filter = 1`), `accept_redirects = 0`, `accept_ra = 0`, `tcp_syncookies = 1`, `tcp_rfc1337 = 1`
- **`/etc/modprobe.d/titaniumos-blacklist.conf`**: Redirects module loads to `/bin/false` for uncommon protocols (`dccp`, `sctp`, `rds`, `tipc`, `can`, `atm`, etc.), legacy/network filesystems (`cramfs`, `freevxfs`, `jffs2`, `hfs`, `hfsplus`, `udf`, `ntfs3`, `cifs`, `nfs`, `btrfs`, `xfs`, `ceph`, `reiserfs`), DMA/legacy buses (`firewire-*`, `thunderbolt`, `thunderbolt_net`, `parport*`, `pcmcia`, `floppy`, `vivid`), Bluetooth (`bluetooth`, `btusb`, `btrtl`, `btintel`, `btbcm`, `bnep`, `rfcomm`, `hidp`), and webcam `uvcvideo`.
- **`/etc/usbguard/rules.conf`**: Allows internal USB root hubs (`09:00:*`) and wired boot HID keyboards/mice (`03:01:01`, `03:01:02`) while rejecting untrusted USB mass storage (`08:*:*`), wireless/network adapters (`e0:*:*`, `02:*:*`), and unapproved hotplug devices by default.
- **`/etc/init/titaniumos-hardening.conf`**: Upstart task applying `/etc/sysctl.d/99-titaniumos-kspp.conf` early during `starting system-services` and auditing `dmsetup status vroot` for active `verity`.

## 5. Toolchain Flags & `hardened_malloc`

- **Compiler/Linker (`make.defaults`)**:
  - `CFLAGS` / `CXXFLAGS`: `-fstack-protector-strong -U_FORTIFY_SOURCE -D_FORTIFY_SOURCE=3 -fstack-clash-protection -fcf-protection=full`
  - `LDFLAGS`: `-Wl,-z,relro,-z,now,-z,noexecstack`
- **`sys-libs/hardened_malloc` (`hardened_malloc-13-r3.ebuild`)**:
  - Built with `CONFIG_SEAL_METADATA=false`, `CONFIG_NATIVE=false`, `CONFIG_WERROR=false` for portable `amd64-titanium` execution across x86_64 CPUs lacking Intel/AMD PKU/MPK (retaining guard slabs, zero-on-free, and slot quarantine).
  - Installs `/usr/lib64/libhardened_malloc.so`, `/usr/bin/with-hardened-malloc`, and `/etc/titaniumos/hardened-malloc-daemons.list` covering 10 system daemons via `/etc/init/<job>.override`:
    `update-engine`, `shill`, `cryptohomed`, `chapsd`, `trunksd`, `attestationd`, `cros-disks`, `chronyd`, `usbguard`, `cras` (`shill`, `cros-disks`, and `chronyd` include `limit as unlimited unlimited` so `RLIMIT_AS` does not block `PROT_NONE` guard arenas; `cras.override` and `usbguard.override` are merged in `titaniumos-hardening`).
