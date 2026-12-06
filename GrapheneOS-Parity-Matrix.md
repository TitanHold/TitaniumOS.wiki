# GrapheneOS Parity Matrix

TitaniumOS applies GrapheneOS's preventative hardening philosophy systematically across ChromiumOS (`amd64-generic` -> `amd64-titanium`).

| Security Domain | Stock ChromiumOS (`amd64-generic`) | GrapheneOS (Android / Pixel) | TitaniumOS (`amd64-titanium`) | TitaniumOS Source Artifacts |
| :--- | :--- | :--- | :--- | :--- |
| **Account & Identity** | Google Gaia OAuth login flow | Offline local profiles; optional sandboxed Play | Offline TPM2-sealed `cryptohome` AuthFactors; Gaia OAuth stripped | `patches/chromiumos/0001-oobe-local-offline-accounts.patch` |
| **Telemetry & Metrics** | UMA metrics, `crash-reporter`, RLZ active | Zero telemetry & crash uploaders | Masked telemetry packages; `metrics_daemon` & `crash_sender` no-ops | `profiles/base/package.mask`, `0003-disable-telemetry-metrics-rlz.patch` |
| **OTA Infrastructure** | Google Omaha endpoints | Signed anti-freeze HTTPS OTA server | **Offutt**: Ed25519 catalog + RSA-4096 payload + anti-freeze TTL + rollback floor | `titaniumos-offutt-config`, `0002-update-engine-offutt-pinning.patch` |
| **Verified Boot** | ChromiumOS `vboot` / `dm-verity` | AVB 2.0 with user-enrolled root key | Owner UEFI `PK`/`KEK`/`db` + `vboot` + mandatory `dm-verity` + FEC | `scripts/generate-keys.sh`, `scripts/build-image.sh` |
| **Kernel Hardening** | Upstream `chromiumos-x86_64` defaults | KSPP + Clang CFI + allocator zeroing | Linux 6.6 `CFI_CLANG`, `LOCK_DOWN_KERNEL_FORCE_CONFIDENTIALITY`, `INIT_ON_ALLOC`/`FREE`, `KFENCE`, IOMMU | `kernel/configs/titaniumos-amd64-hardening.config`, `kernel/cmdline-hardening.txt` |
| **Kernel Attack Surface** | `io_uring`, `userfaultfd`, unused protocols enabled | Disabled `io_uring`, `ptrace`, `kexec` | `io_uring=2`, `userfaultfd=0`, `ptrace_scope=3`, `kexec=1`, `vsyscall=none`, blacklisted FireWire & legacy FS | `files/99-titaniumos-kspp.conf`, `files/titaniumos-blacklist.conf` |
| **Userspace Allocator** | Standard glibc `malloc` for daemons | `hardened_malloc` across apps & daemons | `hardened_malloc` (`CONFIG_SEAL_METADATA=true`) for daemons + PartitionAlloc MiraclePtr for Chromium | `sys-libs/hardened_malloc`, `gn/chromium-titanium.args` |
| **Browser Hardening** | JIT enabled; WebGL/WebUSB/Privacy Sandbox defaults | **Vanadium** (JIT off, WebGL/sensors off, strict site isolation) | JIT disabled globally (per-site opt-in), `SitePerProcess`, `HttpsOnlyMode`, Quad9 DoH, WebGL/WebGPU/WebUSB off | `files/titaniumos-hardening.json`, `files/chrome_dev.conf`, `0004-chromium-vanadium-hardening.patch` |
| **Network Privacy** | Standard `shill` MAC policy | Per-connection Wi-Fi MAC randomization | `shill` `WiFi.ScanMACPolicy=Random` + `randomize-mac.sh` + `nftables` default-drop input | `files/titaniumos-firewall.nft`, `files/randomize-mac.sh` |
| **VM / Container Isolation** | Crostini/crosvm with GPU virgl & permissive LAN routing | Hardened secondary profile isolation | `crosvm` (`enable_gpu_virgl=false`, USB/clipboard off, strict seccomp) + RFC1918/CGNAT/link-local guest blocks | `files/vm-hardening.json`, `files/crosvm-seccomp-strict.policy`, `files/titaniumos-firewall.nft` |
