# Dropped ChromiumOS Features (Tier 1 & Tier 2)

TitaniumOS removes Google-coupled services, legacy 32-bit compatibility layers, high-CVE browser parsers, and unneeded peripheral stacks from upstream ChromiumOS (`amd64-generic`).

## Tier 1: Unconditional Exclusions

### 1. Portage Masked Packages (`profiles/base/package.mask`), Overrides, & USE Flags (`make.defaults`)
| Category | Masked Packages / Overrides / Disabled USE Flags | Rationale |
| :--- | :--- | :--- |
| **Telemetry & Experiments** | `missive`, `private_computing`, `crash-reporter`, `google-breakpad`, `rlz`, `feedback` masked; `chromeos-base/featured` library-only override (`featured-0.0.1-r1000.ebuild`) (`-metrics_uploader -featured -rlz -crash_reporting -feedback -missive -private_computing`) | Removes encrypted Google telemetry queues, PSM active-device pings, RLZ brand tracking, and crash uploaders (`0003`), while stripping `/sbin/featured`, D-Bus activation, and Upstart jobs so zero Finch daemon runs while preserving `libfeatures.so` ABI. |
| **Google Drive & On-Device ML** | `drivefs`, `ml`, `odml`, `federated-service` (`-ml_service -ondevice_speech -ondevice_text_suggestions -ondevice_document_scanner -ondevice_grammar -ondevice_handwriting -odml -federated_service`) | Drops Google Drive FUSE integration and large TFLite/protobuf ML pipelines. |
| **Enterprise AD / SMB / RMA** | `authpolicyd`, `smbprovider`, `smbfs`, `rmad`, `diagnostics` (`-kerberos -kerberos_daemon -samba -smbprovider -diagnostics -diagnostics-minidiag -rmad -oobe_config`) | Strips Active Directory/Kerberos/Samba parsing surface (`0009` guards optional `SmbfsHelper`), RMA factory shims, and privileged `cros_healthd` introspection. |
| **Dead Hardware & Broadcasts** | `hiberman`, `p2p`, `net-dns/avahi`, `hammerd`, `hps`, `rgbkbd`, `biod`, `modemmanager`, `hermes`, `usb_bouncer` (`-hiberman -cros_p2p -avahi -zeroconf -cros_ec -ec_efs -hammerd -hps -rgbkbd -biod -cellular -modemmanager -usb_bouncer`) | Removes unused hibernation (`CONFIG_HIBERNATION` is off), LAN mDNS/P2P listeners, Chromebook-specific MCU helpers, USB bouncer, and WWAN modem stacks. |
| **Archive FUSE Auto-Mounters** | `sys-fs/rar2fs`, `sys-fs/fuse-zip`, `sys-fs/avfs` (`0005` blocks `ArchiveMounter::CanMount()`) | Prevents untrusted external drives or downloads from triggering native C/C++ archive FUSE parsers. |
| **Captive Portal & Time Sync** | `net-misc/tlsdate` masked + `0005-degoogle-captive-portal-and-time.patch` + `chrony-nts.conf` (`-network_time`) | Disables `shill` Google captive-portal probes and `tlsdated`, replacing time sync with NTS-authenticated `chrony` (`time.cloudflare.com`, `nts.netnod.se`). |

### 2. Chromium & Ash Subsystem Exclusions (`gn/chromium-titanium.args`)
- `pdf_enable_v8 = false` & `pdf_enable_xfa = false` — removes PDFium JavaScript and XFA forms while keeping static PDF rendering.
- `enable_nacl = false`, `enable_plugins = false`, `enable_ppapi = false`
- `enable_assistant = false`, `enable_cros_libassistant = false`, `enable_soda = false`, `enable_speech_service = false`, `enable_web_speech = false`
- `enable_nearby_sharing = false`, `enable_phonehub = false`, `enable_fast_pair = false`, `enable_smart_lock = false`
- `enable_service_discovery = false`, `enable_dial_discovery = false`, `enable_cast_receiver = false`
- `enable_vr = false`, `enable_openxr = false`, `enable_background_mode = false`, `enable_background_contents = false`, `enable_supervised_users = false`, `use_kerberos = false`, `enable_captive_portal_detection = false`

### 3. Linux 6.6 Kernel Exclusions (`titaniumos-amd64-hardening.config`)
- **32-bit syscall / compat layer**: `CONFIG_IA32_EMULATION`, `CONFIG_X86_X32_ABI`, `CONFIG_COMPAT` disabled.
- **Debug / Tracing / Firmware bypasses**: `CONFIG_STAGING`, `CONFIG_DEBUG_FS`, `CONFIG_KPROBES`, `CONFIG_FTRACE`, `CONFIG_FUNCTION_TRACER`, `CONFIG_KGDB`, `CONFIG_MAGIC_SYSRQ`, `CONFIG_ACPI_CUSTOM_METHOD`, `CONFIG_EFI_TEST`, `CONFIG_X86_MSR` disabled.
- **Complex / Network FS & Legacy Buses**: `NFS_FS`, `CIFS`, `NTFS3_FS`, `BTRFS_FS`, `XFS_FS`, `REISERFS_FS`, `CEPH_FS`, `PARPORT`, `PCMCIA`, `ISDN`, `INFINIBAND`, `NFC`, `HAMRADIO`, `FIREWIRE`, `BLK_DEV_FD` disabled.

---

## Tier 2: Hardened Defaults & Optional Profiles

1. **Bluetooth, Printing, Scanning, & Camera Off by Default**:
   - Masked `bluez`, `floss`, `cups`, `cups_proxy`, `lorgnette`, `sane-backends`, `cros-camera`; `chromeos-base/titaniumos-cups-stub` provides a fail-closed `libcups.so.2` ABI stub for prebuilt `chromeos-chrome` while `net-print/cups` remains masked; kernel `CONFIG_BT`, `CONFIG_USB4`, `CONFIG_USB_VIDEO_CLASS` disabled; policy enforces `PrintingEnabled: false`, `VideoCaptureAllowed: false`, `AudioCaptureAllowed: false`.
   - `media-libs/mesa-llvmpipe` is masked and replaced by `media-libs/mesa-reven` (`Mesa 24.0.9`, `0007-mesa-reven-dmabuf-mmap.patch`).
2. **Extensions, Popups, & External Storage Blocked by Default**:
   - `ExtensionInstallBlocklist: ["*"]`, `ExternalStorageDisabled: true`, `DefaultPopupsSetting: 2` enforced in `titaniumos-hardening.json`.
3. **USBGuard & Thunderbolt/USB4 Blocking**:
   - `/etc/usbguard/rules.conf` permits root hubs (`09:00:*`) and wired boot HID keyboards/mice (`03:01:01`, `03:01:02`) while rejecting untrusted USB storage (`08:*:*`) and wireless/network dongles (`e0:*:*`, `02:*:*`) by default; `thunderbolt`/`thunderbolt_net` blacklisted.
4. **Profile Variants (`overlay-amd64-titanium/profiles/`)**:
   - **`profiles/base` (Default)**: Pure TPM 2.0 (`-tpm tpm2 -tpm_dynamic` + `0011-vboot-tpm2-uefi-nvread-authread.patch` + `0012-libhwsec-tpm2-uefi-current-user-pcr11.patch`, no `tpm_insecure_fallback`), screen locking enabled, hardened `crosvm` enabled.
   - **`profiles/appliance`**: Inherits `profiles/base`, sets `-kvm_host -crosvm -vm_host -crosvm_strict_isolation -containers -crosvm-gpu -virtio_gpu`, and masks `crosvm`, `vm_host_tools`, `chunnel`, `seneschal`, and `termina-dlc` when Linux guest VMs are not required.
   - **`profiles/dev-autologin`**: Inherits `profiles/base` and enables `titaniumos_autologin` + `tpm_insecure_fallback` strictly for automated headless KVM/Hyper-V CI testing (`0008`).

---

## Preserved Security Invariants ("Do NOT Drop")

- `CONFIG_USER_NS=y`, `CONFIG_SECCOMP=y`, `CONFIG_SECCOMP_FILTER=y`, and `minijail` (required by Chromium & daemon sandboxes)
- Pure TPM 2.0 core stack (`trunksd`, `tpm_managerd`, `cryptohomed`, `chapsd`, `attestationd`) with `-tpm tpm2 -tpm_dynamic` + `0011` + `0012` for hardware-sealed local accounts
- `update_engine` + `vboot_reference` + `dm-verity` (`dm_verity.error_behavior=eio`) for verified A/B Offutt updates
- Chromium's native `PartitionAlloc` + `BackupRefPtr` (`MiraclePtr`)
