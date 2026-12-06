# Kernel & Memory Hardening

Pillar 2 aligns the Linux 6.6 LTS (`chromeos-6.6`) kernel, toolchain compiler flags, runtime sysctls, and userspace system daemon allocators with Kernel Self Protection Project (KSPP) and GrapheneOS baselines.

## 1. Kernel Compile-Time Hardening (`kernel/configs/titaniumos-amd64-hardening.config`)

Applied on top of `chromiumos-x86_64` splitconfig:

- **Control-Flow Integrity & Toolchain**:
  - `CONFIG_CC_IS_CLANG=y`, `CONFIG_CFI_CLANG=y` with `# CONFIG_CFI_PERMISSIVE is not set`
  - `CONFIG_STACKPROTECTOR_STRONG=y`, `CONFIG_FORTIFY_SOURCE=y`, `CONFIG_HARDENED_USERCOPY=y` (`_FALLBACK` disabled)
  - `CONFIG_STRICT_KERNEL_RWX=y`, `CONFIG_STRICT_MODULE_RWX=y`, `CONFIG_ZERO_CALL_USED_REGS=y`, `CONFIG_INIT_STACK_ALL_ZERO=y`
  - `CONFIG_RANDOMIZE_BASE=y`, `CONFIG_RANDOMIZE_MEMORY=y`, `CONFIG_RANDOMIZE_KSTACK_OFFSET_DEFAULT=y`
- **Heap, Slab, & Page Allocators**:
  - `CONFIG_INIT_ON_ALLOC_DEFAULT_ON=y`, `CONFIG_INIT_ON_FREE_DEFAULT_ON=y`
  - `CONFIG_SLAB_FREELIST_RANDOM=y`, `CONFIG_SLAB_FREELIST_HARDENED=y`
  - `CONFIG_SHUFFLE_PAGE_ALLOCATOR=y`, `CONFIG_KFENCE=y`, `CONFIG_VMAP_STACK=y`
- **Lockdown, Verified Boot, & Hardware DMA Isolation**:
  - `CONFIG_SECURITY_LOCKDOWN_LSM_EARLY=y`, `CONFIG_LOCK_DOWN_KERNEL_FORCE_CONFIDENTIALITY=y`
  - `CONFIG_MODULE_SIG=y`, `CONFIG_MODULE_SIG_FORCE=y`, `CONFIG_MODULE_SIG_SHA512=y`
  - `CONFIG_DM_VERITY=y`, `CONFIG_DM_VERITY_FEC=y`, `CONFIG_DM_VERITY_VERIFY_ROOTHASH_SIG=y`
  - `CONFIG_INTEL_IOMMU_DEFAULT_ON=y`, `CONFIG_AMD_IOMMU=y`, `CONFIG_AMD_IOMMU_V2=y`
  - CPU mitigations: `MITIGATION_PAGE_TABLE_ISOLATION`, `MITIGATION_RETPOLINE`, `MITIGATION_IBRS_ENTRY`, `MITIGATION_RFDS`, `X86_KERNEL_IBT`
- **Mandatory Sandbox Invariants (Preserved)**:
  - `CONFIG_USER_NS=y`, `CONFIG_SECCOMP=y`, `CONFIG_SECCOMP_FILTER=y` (required by Chromium, `minijail`, and `crosvm`)
- **Disabled Attack Surface (`is not set`)**:
  - **32-bit Compat & Tracing**: `CONFIG_IA32_EMULATION`, `CONFIG_X86_X32_ABI`, `CONFIG_COMPAT`, `CONFIG_STAGING`, `CONFIG_DEBUG_FS`, `CONFIG_KPROBES`, `CONFIG_FTRACE`, `CONFIG_FUNCTION_TRACER`, `CONFIG_KGDB`, `CONFIG_MAGIC_SYSRQ`, `CONFIG_ACPI_CUSTOM_METHOD`, `CONFIG_EFI_TEST`, `CONFIG_X86_MSR`
  - **Dangerous Interfaces**: `CONFIG_DEVMEM`, `CONFIG_DEVKMEM`, `CONFIG_DEVPORT`, `CONFIG_PROC_KCORE`, `CONFIG_KEXEC`, `CONFIG_KEXEC_FILE`, `CONFIG_HIBERNATION`, `CONFIG_IO_URING`, `CONFIG_USERFAULTFD`, `CONFIG_MODIFY_LDT_SYSCALL`, `CONFIG_LEGACY_VSYSCALL_EMULATE`, `CONFIG_LEGACY_VSYSCALL_XONLY` (`CONFIG_LEGACY_VSYSCALL_NONE=y`), `CONFIG_BINFMT_MISC`, `CONFIG_INET_DIAG`
  - **Complex FS, Legacy Buses, & Tier 2 Stacks**: `CONFIG_NFS_FS`, `CONFIG_CIFS`, `CONFIG_NTFS3_FS`, `CONFIG_BTRFS_FS`, `CONFIG_XFS_FS`, `CONFIG_REISERFS_FS`, `CONFIG_CEPH_FS`, `CONFIG_PARPORT`, `CONFIG_PCMCIA`, `CONFIG_ISDN`, `CONFIG_INFINIBAND`, `CONFIG_NFC`, `CONFIG_HAMRADIO`, `CONFIG_FIREWIRE`, `CONFIG_BLK_DEV_FD`, `CONFIG_BT`, `CONFIG_USB4`, `CONFIG_USB_VIDEO_CLASS`
- **Post-Quantum Symmetric / Hash Hygiene**:
  - **Enabled (`=y`)**: `CONFIG_CRYPTO_SHA512`, `CONFIG_CRYPTO_SHA3`, `CONFIG_CRYPTO_AES`, `CONFIG_CRYPTO_XTS`, `CONFIG_CRYPTO_CHACHA20POLY1305`
  - **Disabled (`is not set`)**: `CONFIG_CRYPTO_MD4`, `CONFIG_CRYPTO_DES`, `CONFIG_CRYPTO_DES3_EDE_X86_64`, `CONFIG_CRYPTO_BLOWFISH`, `CONFIG_CRYPTO_CAST5`, `CONFIG_CRYPTO_CAST6`, `CONFIG_CRYPTO_ARC4`

## 2. Kernel Command Line (`kernel/cmdline-hardening.txt`)

```text
slab_nomerge init_on_alloc=1 init_on_free=1 page_alloc.shuffle=1
randomize_kstack_offset=on vsyscall=none debugfs=off lockdown=confidentiality
iommu=force intel_iommu=on amd_iommu=on efi=disable_early_pci_dma
pti=on mitigations=auto,nosmt spectre_v2=on spec_store_bypass_disable=on
l1tf=full,force mds=full,nosmt gather_data_sampling=force
oops=panic panic=10 dm_verity.error_behavior=eio
```

## 3. Runtime Sysctls, Blacklists, USBGuard, & Boot Enforcement

Installed by `chromeos-base/titaniumos-hardening`:
- **`/etc/sysctl.d/99-titaniumos-kspp.conf`**:
  - `kernel.kptr_restrict = 2`, `kernel.dmesg_restrict = 1`, `kernel.perf_event_paranoid = 3`
  - `kernel.unprivileged_bpf_disabled = 1`, `net.core.bpf_jit_harden = 2`
  - `kernel.yama.ptrace_scope = 3`, `kernel.io_uring_disabled = 2`, `vm.unprivileged_userfaultfd = 0`
  - `vm.mmap_rnd_bits = 32`, `fs.suid_dumpable = 0`, `kernel.core_pattern = |/bin/false`
  - `fs.protected_symlinks = 1`, `fs.protected_hardlinks = 1`, `fs.protected_fifos = 2`, `fs.protected_regular = 2`
  - Strict IPv4/IPv6 anti-spoofing (`rp_filter = 1`), `accept_redirects = 0`, `accept_ra = 0`, `tcp_syncookies = 1`
- **`/etc/modprobe.d/titaniumos-blacklist.conf`**: Redirects module loads to `/bin/false` for uncommon protocols (`dccp`, `sctp`, `rds`, `tipc`, `can`, `atm`), legacy/network filesystems (`cramfs`, `freevxfs`, `jffs2`, `hfs`, `hfsplus`, `udf`, `ntfs3`, `cifs`, `nfs`, `btrfs`, `xfs`, `ceph`, `reiserfs`), DMA/legacy buses (`firewire-*`, `thunderbolt`, `thunderbolt_net`, `parport*`, `pcmcia`, `floppy`), Bluetooth (`bluetooth`, `btusb`, etc.), and webcam `uvcvideo`.
- **`/etc/usbguard/rules.conf`**: Allows internal USB root hubs and wired boot HID keyboards/mice while rejecting untrusted USB mass storage (`08:*:*`) and wireless/network adapters by default.
- **`/etc/init/titaniumos-hardening.conf`**: Upstart task applying `/etc/sysctl.d/99-titaniumos-kspp.conf` early during `starting system-services` and auditing `dmsetup status vroot` for active `verity`.

## 4. Toolchain Flags & `hardened_malloc`

- **Compiler/Linker (`make.defaults`)**:
  - `CFLAGS` / `CXXFLAGS`: `-fstack-protector-strong -D_FORTIFY_SOURCE=3 -fstack-clash-protection -fcf-protection=full`
  - `LDFLAGS`: `-Wl,-z,relro,-z,now,-z,noexecstack`
- **`sys-libs/hardened_malloc` (`hardened_malloc-13.ebuild`)**:
  - Built with `CONFIG_SEAL_METADATA=true`, `CONFIG_NATIVE=false` for portable `amd64-titanium` builds.
  - Installs `/usr/lib64/libhardened_malloc.so`, `/usr/bin/with-hardened-malloc`, and `/etc/titaniumos/hardened-malloc-daemons.list` (`update_engine`, `shill`, `cryptohomed`, `chapsd`, `crosvm`, `trunksd`, `attestationd`).
